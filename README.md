# Performance-Testing-DR704
Project Overview  This project focuses on performance testing using Apache JMeter to evaluate application performance, response time, throughput, and system stability under different load conditions.  Tools &amp; Technologies  Apache JMeter  Command Prompt (CLI)  JTL Report  HTML Dashboard Report
Testing Activities

Created and executed JMeter Test Plans.

Configured Thread Groups and HTTP Requests.

Performed load and performance testing.

Monitored response time, throughput, and error percentage.

Executed test plans in Non-GUI mode using command-line commands.

Generated HTML performance reports for result analysis.

Execution Command

jmeter -n -t "Test Plan DR704 Performance Testing.jmx" -l "results.jtl" -e -o "html-report"

Reports

results.jtl – Test execution results.

html-report – HTML dashboard containing performance metrics.

Objective

To understand application behavior under load, identify performance issues, and analyze system performance using Apache JMeter.
