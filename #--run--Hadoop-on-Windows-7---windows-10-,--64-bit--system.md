#  hadoop_example run on Windows 7 / windows 10 ,  64 bit  system
注意：新版hadoop已經無法用此方法
1. ### download http://crawlzilla.nchc.org.tw/hadoop/hadoop_lib_workspace.zip
注意：此壓縮檔 bin 內容僅支援 win7/win10 64 bit!

2. ### 將內容解壓縮到 D:\waue\hadoop_lib_workspace 

3. ### 設定 path = D:\waue\hadoop_lib_workspace\bin 

4. ### 在 eclipse 建立專案  ( 省略 : )
(    https://dzone.com/articles/hadoop-basics-creating ) <br>
(    http://www.ilovelanguages.com/IDP/files/French.txt  ) <br>

5. ### Add external jars => D:\waue\hadoop_lib_workspace\lib 

6. ### Add external class => D:\waue\hadoop_lib_workspace\bin

7. ### 上方控制列 run -> run configurations -> java application -> environment ->HADOOP_HOME => D:\waue\hadoop_lib_workspace

8. ### 右鍵點選程式碼 -> run as -> java application 

