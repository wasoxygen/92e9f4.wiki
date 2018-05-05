4 May 2018

0xCF5609B003B2776699EEA1233F7C82D5695CC9AA
0xCf5609B003B2776699eEA1233F7C82D5695cC9AA

100000000000000000

uint256 numberOfDays, 
uint256 _goal, 
uint8 _bonusPercent, 
address _destination

180,
100000000000000000,
10,
0x5fCc0Ba549683f3211F933997B68c09B6f92E9F4

180,100000000000000000,10,0x5fCc0Ba549683f3211F933997B68c09B6f92E9F4

Remix requires large integers to be provided as strings.

180,"100000000000000000",10,0x5fCc0Ba549683f3211F933997B68c09B6f92E9F4
100000000000000000 is the funding goal
10000000000000000 is the bonus pool (value in contract)

0xbbf289d846208c16edc8474705c748aff07732db address of contract

http://remix.ethereum.org/#optimize=false&version=soljson-v0.4.23+commit.124ca40d.js

3300000000000000 first pledge
calling pledge function passing in 3300000000000000 as parameter but with value 3200000000000000

"transaction mined but execution failed"
0x692a70d2e424a56d2c6c27aa97d1a86395877b3a address of failed contract

Pledge #1 trying again with 3300000000000000 as parameter and value
0x14723a09acff6d2a60dcdf7aa4aff308fddc160c source address

"transaction mined and execution succeed"

69496 gas - transaction cost 
47712 gas - execution cost

"Ethereum gas units each have a price that can be specified in a transaction. This is typically measured in Gwei."

0x14723a09acff6d2a60dcdf7aa4aff308fddc160c balanceOf now shows 
0: uint256: 3630000000000000


Pledge #2 from 0x14723a09acff6d2a60dcdf7aa4aff308fddc160c 
    100000000000 amount
3630110000000000 new balance 


Pledge #3 from 0x4b0897b0513fdc7c541b6d9d7e929c4e5364d2db
90909090909 amount
"transaction mined and execution succeed"
99999999999 new balance

what is the sum of all pledges?


recompiling and relaunching with getTotalPledges function

fresh clean start 
0xca35b7d915458ef540ade6068dfe2f44e8fa733c sponsor address

0x0dcd2f752394c41875e259e00bb44fd505297caf
3,"100000000000000",10,0x5fCc0Ba549683f3211F933997B68c09B6f92E9F4

Pledge #4 from 0xca35b7d915458ef540ade6068dfe2f44e8fa733c
90909090909 amount

In Remix using **Javascript VM** environment

Creating Fundski_2018 with parameters

uint256 numberOfDays, 
uint256 _goal, 
uint8 _bonusPercent, 
address _destination

3,"10000",25,0x5fCc0Ba549683f3211F933997B68c09B6f92E9F4

added parameterless pledge function
Creating 
3,"10000",25,0x5fCc0Ba549683f3211F933997B68c09B6f92E9F4

Pledge() with value 200
"execution failed"

Pledge(500) with value 500
"failed"

_sponsor can't pledge_

Pledge() with value 250 from 0x14723a09acff6d2a60dcdf7aa4aff308fddc160c
"execution succeed"

getTotalPleges()
250

balanceOf(0x14723a09acff6d2a60dcdf7aa4aff308fddc160c)
250

added getDeadline()
3,"10000",25,0x5fCc0Ba549683f3211F933997B68c09B6f92E9F4


Turned off compiler warnings for "now" (Block timestamp: Semantics maybe unclear)

created new contract, 5 minutes
added pledges from 4 sources

