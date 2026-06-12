# Research: sources/linux/drivers/net/ethernet/faraday/Makefile

## Purpose
This Makefile maps Faraday Ethernet Kconfig symbols to their driver objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_FTGMAC100) += ftgmac100.o` builds the Gigabit driver.
- `obj-$(CONFIG_FTMAC100) += ftmac100.o` builds the 10/100 driver.

## Control Flow
There is no runtime control flow. Kbuild includes each object according to the tristate value of its corresponding Kconfig symbol.

## Dependencies
- Depends on Kconfig symbols from `faraday/Kconfig`.
- `ftgmac100.o` is produced from `ftgmac100.c` and `ftgmac100.h`.
- `ftmac100.o` is outside this work item but shares the same vendor directory.

## Integration Points
- Participates in the parent Ethernet build when Faraday drivers are selected.
- The generated objects register their respective platform drivers.

## Risks
- Any future source split for FTGMAC100 or FTMAC100 would require this Makefile to include additional objects.
- Forced Kconfig symbols can make this file compile drivers even if architecture dependencies are bypassed.

## Test/Build Signals
- `CONFIG_FTGMAC100=y` should link `ftgmac100.o` built-in; `m` should build it as a module object.
- `CONFIG_FTMAC100` similarly controls `ftmac100.o`.
- Disabling both symbols should leave the Faraday directory with no built driver objects.
