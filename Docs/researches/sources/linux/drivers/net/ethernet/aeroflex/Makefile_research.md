# Research: sources/linux/drivers/net/ethernet/aeroflex/Makefile

## Purpose
This Makefile builds the Aeroflex Gaisler GRETH Ethernet MAC driver.

## Important APIs/Data Structures
- `obj-$(CONFIG_GRETH) += greth.o` is the only object rule.

## Control Flow
Kbuild enters this directory when the parent Ethernet Makefile includes `aeroflex/` through `CONFIG_GRETH`. The same symbol then selects `greth.o`.

## Dependencies
The file depends on Kbuild and `CONFIG_GRETH` from `aeroflex/Kconfig`. It assumes `greth.c` exists locally.

## Integration Points
It links the GRETH Kconfig symbol to the GRETH platform driver implementation.

## Risks
Using `CONFIG_GRETH` for both parent directory selection and local object selection is redundant but harmless; symbol renames must update both Makefiles. Any source split would require additional object composition here.

## Test/Build Signals
With `CONFIG_GRETH=m`, the expected output is a `greth.ko` module. Built-in selection should link `greth.o` into the Ethernet driver set.
