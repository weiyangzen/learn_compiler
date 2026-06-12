# Research: sources/linux/drivers/net/wireless/realtek/rtlwifi/rtl8821ae/Makefile

## Purpose
This Makefile builds the RTL8821AE rtlwifi PCI driver module from its chip-specific implementation objects.

## Important APIs/Data Structures
- `rtl8821ae-objs` lists `dm.o`, `fw.o`, `hw.o`, `led.o`, `phy.o`, `pwrseq.o`, `rf.o`, `sw.o`, `table.o`, and `trx.o`.
- `obj-$(CONFIG_RTL8821AE) += rtl8821ae.o` ties the module to the kernel configuration symbol.

## Control Flow
Kbuild links the listed object files into `rtl8821ae.o` when `CONFIG_RTL8821AE` is enabled. The resulting module provides the driver registered by its `sw.o` implementation.

## Dependencies
- Depends on Kconfig enabling `CONFIG_RTL8821AE`.
- Each listed object depends on shared rtlwifi infrastructure and local headers such as `def.h`.

## Integration Points
- Defines the compilation unit boundary for the RTL8821AE driver.
- The included `def.h` file in this work item supplies chip constants used by several of these objects.

## Risks
- Missing objects cause unresolved symbols or incomplete driver behavior.
- Object order rarely matters for linking, but the list must include all chip subsystems expected by the HAL operation table.

## Test/Build Signals
- Build signal: enabling `CONFIG_RTL8821AE` produces `rtl8821ae.o` without unresolved symbols.
- Runtime signal: successful module load and PCI probe depend on all listed subsystem objects being linked.
