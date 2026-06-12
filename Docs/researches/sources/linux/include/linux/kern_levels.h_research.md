# Research: sources/linux/include/linux/kern_levels.h

## Purpose
`kern_levels.h` defines printk log-level prefixes and numeric log-level constants.

## Important APIs and Data Structures
String prefixes include `KERN_EMERG`, `KERN_ALERT`, `KERN_CRIT`, `KERN_ERR`, `KERN_WARNING`, `KERN_NOTICE`, `KERN_INFO`, `KERN_DEBUG`, `KERN_DEFAULT`, and `KERN_CONT`. Numeric constants include scheduler/default levels and emergency through debug levels.

## Control Flow
Printk call sites prefix messages with the string constants; printk parsing interprets the SOH-prefixed level. Continued lines use `KERN_CONT` for special concatenation behavior.

## Dependencies
The header is self-contained and relies on the printk convention that ASCII SOH plus a level character marks message priority.

## Integration Points
All logging paths, `printk()`, `pr_*()` wrappers, and early boot logging use these constants.

## Risks
The comment warns `KERN_CONT` is not generally SMP-safe and should be limited to core/arch early boot style cases. Incorrect prefixes can cause unexpected log priority or continuation behavior.

## Test/Build Signals
Build signals are pervasive because printk wrappers include these constants. Runtime signals include correct dmesg priorities, console loglevel filtering, and continued-line handling.
