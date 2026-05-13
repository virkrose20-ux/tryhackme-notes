# Offensive Security Intro - FakeBank Lab
##What I did 
- Used directory enumeration to find hidden pages on a fake banking website
- Discovered an unlinked/hidden transfer page
- Used it to perform a simulated unauthorized bank transfer in a safe lab environment

  ## Key Concepts Learned
  - Offensive security = thinking like an attacker to find weaknesses
  - Hidden pages are not secure if acccess control is missing
  - Websites can have "attack surfaces" beyond visible pages

 ## Tool Used 
 - dirb (directory brute-forcing tool)

## Main Lesson 
Security should never rely on hiding pages. Proper authorization checks are required to protect sensitive actions like financial transactions.

## Reflection 
This lab showed how attackers can discover hidden functionality and exploit weak access control.
