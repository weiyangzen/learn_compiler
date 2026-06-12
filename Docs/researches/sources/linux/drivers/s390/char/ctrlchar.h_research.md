# Research: sources/linux/drivers/s390/char/ctrlchar.h

## Purpose
`ctrlchar.h` declares the shared s390 terminal control-character interface. It lets console and tty drivers interpret special caret-prefixed input consistently without duplicating sysrq and tty-control mapping logic.

## Important APIs/Data Structures
The header declares `ctrlchar_handle()`, defines result markers `CTRLCHAR_NONE`, `CTRLCHAR_CTRL`, `CTRLCHAR_SYSRQ`, and `CTRLCHAR_MASK`, and conditionally defines `struct sysrq_work` plus `schedule_sysrq_work()` under `CONFIG_MAGIC_SYSRQ`.

## Control Flow
The header has no runtime control flow. Its constants define how callers interpret `ctrlchar_handle()` results: no match, a sysrq sequence, or a tty control character stored in the low byte with `CTRLCHAR_CTRL` set.

## Dependencies
It includes tty, sysrq, and workqueue headers because the function signature and optional sysrq work structure expose those types. Consumers must be terminal-like drivers that have a `struct tty_struct` available.

## Integration Points
`ctrlchar.c` implements the declared functions. `con3215.c` includes this header to process line-mode input, and other s390 terminal code can use the same contract.

## Risks
The numeric marker layout reserves the low byte for the actual character and uses upper bits for classification. Changing those values would require all callers to update their masks and comparisons. Including sysrq/workqueue headers in a shared terminal header can broaden compile dependencies.

## Test/Build Signals
Build validation is mostly compile-time: users should include the header with and without magic sysrq enabled. Runtime validation belongs to `ctrlchar.c` consumers and should confirm the returned marker bits are interpreted correctly.
