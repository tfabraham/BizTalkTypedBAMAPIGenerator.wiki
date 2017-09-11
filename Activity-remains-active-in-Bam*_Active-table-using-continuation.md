I am using your tool to great effect, however my requirement is to log across multiple applications which means that I need to use continuation.

When continuation is set on the object by using the EnableContinuation() function it appears that the activity is left "active" and remains in the bam*_Active table

When the final call is written and the activity is complete the data in the active table is updated, but the data does not get moved to the completed table.

1. Is this a problem?
1. How can I make this data move.  The completed flag in the active table is set to 1, sql and sql agent seems to be running fine.

---

It's always quite tricky to get continuations to fully work properly.  In addition to having the SSIS jobs, tracking host(s) and SQL Agent jobs running, you have to be sure to call the EndXActivity() method in each application.  If you don't end the activity in each step you could see the behavior you're describing.  Your best bet for this is the MSDN Forums for BizTalk.

---

Thanks for the response Tom,  

Have managed to resolve it, you are correct that I was not calling endactivity() at the end of each write.  Once I did this the activity was moved to the correct db table and marked as closed.
