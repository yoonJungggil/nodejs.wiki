import java.net.*;
import java.io.*;
import java.text.SimpleDateFormat;
import java.util.Calendar;
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.io.ObjectInputStream;
import java.io.ObjectOutputStream;
import java.net.Socket;
import java.net.UnknownHostException;
import java.util.*;
public class ThreadClient {
    public static void main(String[] args) {
        System.out.println("클라이언트 프로그램 작동.....");
  StringTokenizer stk = new StringTokenizer(args[0],",");
  String s1[] =new String[5];
     int dd=0;
  while(stk.hasMoreTokens()) {
    dd++;
   s1[dd] =stk.nextToken();
   }
   int startnum = 0;
   int endnum = 0;

  try {
   startnum = Integer.parseInt(s1[1]);
   endnum =Integer.parseInt(s1[2]);

  }catch(NumberFormatException e) {
   System.out.println("입력범위오류");
  } 
        Socket socket = null;
        String line;   //서버로부터 읽어온 문자열 저장
        int cnt=0;
       
        try {
          //접속할 서버의 ip를 입력받아 접속 실행
            //socket = new Socket(args[0], 2007);
          //socket = new Socket("127.0.0.1", 1005);
          socket = new Socket("221.132.72.99", 1005);

          
          
          //클라이언트로 내용을 출력할 객체 생성
            BufferedWriter writer = new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()));
           
            //버퍼에 문자열을 기록함
            for(int i = startnum; i < endnum; i++){
         
             writer.write("TEST00" + i + "\n");           
           }  //writer.newLine();
        
            //버퍼에 누적된 내용을 Client로 전송함 
            writer.flush();
           
            BufferedReader reader = new BufferedReader(new InputStreamReader(socket.getInputStream()));
            String result = reader.readLine();
            System.out.println("result : [" + result + "]");
           
            /*
           //Handler 클래스로 client 소켓 전송
           Handler handler = new Handler(socket);
           //스레드 시작, run() 호출
           handler.start();
              */ 
            /*
            InetAddress ia = socket.getInetAddress();
            int port = socket.getLocalPort();// 접속에 사용된 PORT
            String ip = ia.getHostAddress(); // 원격 Client IP
           
            System.out.print("클라이언트 접속-Local Port: "+ port);
            System.out.println(" Server IP: " + ip);
            */
           
            /*
            //서버로부터 데이터를 입력받아 버퍼에 저장합니다.
            BufferedReader reader = new BufferedReader(new InputStreamReader(socket.getInputStream()));
           
            //버퍼로부터 한 라인씩 읽어 출력합니다.
            while(true){
                try{
                    //cnt++;
                    //System.out.println("순환중입니다.:" + cnt);
               
                    //서버로부터 출력되는 내용을 읽어오기위해
                    //순환하면서 기다립니다.
                    line = reader.readLine();
                   
                    //서버쪽에서 Socket이 닫히면 null 값이
                    //전송됨으로 순환문을 벗어납니다.
                    if (line == null){
                        break;
                    }
                   
                    //불규칙적으로 입력되는 데이터를 입력 받을시 지정
                    //Thread.sleep(10);
                   
                    System.out.println(line);
                }catch(Exception e){
                    System.out.println(e.toString());
                }
            }
            */
           
        } catch(IOException ioe) {
            System.err.println("Exception generated...");
        } finally {
            try {
                socket.close();
                System.out.println("서버와의 접속을 종료합니다.");
            } catch(Exception ignored) {}
        }
    /*
        //아무키나 누를 때까지 대기합니다.
        InputStream is = System.in;
        try{
            is.read();
        }catch(Exception e){
           
        }
        */  
        System.out.println("서버 프로그램 실행을 종료합니다.");       
    }
   
}  

-----------------

import java.io.*;
import java.net.*;
import java.util.*;
public class gpsClient  {


 private Socket socket=null;
 private gpsServer server=null;
 private BufferedReader br=null;
 private BufferedWriter bw=null;

 public gpsClient(String ip, int port, String name) throws IOException {
  
  System.out.println(ip+"   "+port);
  try {
   socket=new Socket(ip, port);
   br=new BufferedReader(new InputStreamReader(socket.getInputStream()));
   bw=new BufferedWriter(new OutputStreamWriter(socket.getOutputStream()));
   System.out.println(ip+"   "+port);
   bw.write(name);
   bw.newLine();
   bw.flush();
   
  } catch (IOException e) {
   System.out.println("Fail to connection!!");
   throw e;
  }
  
  ReceiveMessage r=new ReceiveMessage(br, this);
  r.start();
 }
 
 public static void main(String args[]) {
   //int port=5777;
   //String ip="127.0.0.1";
   String name="gpsTrain";
   

   gpsClient c;
   StringTokenizer stk = new StringTokenizer(args[0],",");
   String s1[] =new String[5];
   int dd=0;
   while(stk.hasMoreTokens()) {
     dd++;
    s1[dd] =stk.nextToken();
    }
    int startnum = 0;
    int endnum = 0;

   try {
    startnum = Integer.parseInt(s1[1]);
    endnum =Integer.parseInt(s1[2]);

   }catch(NumberFormatException e) {
    System.out.println("입력범위오류");
   } 

   String ip="221.132.72.99";
   int port=5777;
  
   //int port=5777;
   //String ip="127.0.0.1";


   try {
    c=new gpsClient(ip, port, name);
    c.startSocket(startnum,endnum);
    //c.run();

   } catch (IOException e) {
    System.out.println("소켓 생성에 실패했습니다.");
   }

   try {
    new gpsClient(ip, port, name);
   } catch (IOException e) {
    System.exit(-1);
   }
   
   
  }


 
 

public void startSocket(int startnum,int endnum) {
  String str="start";

       if (!str.equals("")) {
   for (int i=startnum;i<=endnum ;i++ )    {
    str=  Integer.toString(i)+"aaaaaaaaaaaa";
    try {
     bw.write(str);
     bw.newLine();
     bw.flush();
            System.out.println(str);
    } catch (IOException e) {
     System.out.println("데이터 전송에 실패했습니다.");
    }
    }
    }
 

 } 

 

 

 


 public void message(String str) {
   System.out.println (str);
 }
 
 

//=============================================================================================

 class ReceiveMessage extends Thread {
  
  BufferedReader br=null;
  gpsClient client=null;

  public ReceiveMessage(BufferedReader br, gpsClient c) {
   this.client=c;
   this.br=br;
  }
  
  public void run() {
   
   String str="";
   
   while (true) {
    try {
     str=br.readLine();
     if (str!=null) {
      client.message(str);
     }
    } catch (IOException e) {
     
    }
     
   } // end of while
  }  // end of run ()
 }  // end of class ReceiveMessage
}    // end of class gpsClient