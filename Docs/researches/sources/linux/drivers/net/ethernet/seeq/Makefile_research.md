# Research: sources/linux/drivers/net/ethernet/seeq/Makefile

## Purpose
- Maps SEEQ Kconfig symbols to the object files built for the kernel or modules.

## Important APIs/Data Structures
- `obj-$(CONFIG_ARM_ETHER3) += ether3.o` builds the Acorn/ANT Ether3 driver when selected.
- `obj-$(CONFIG_SGISEEQ) += sgiseeq.o` builds the SGI Seeq8003 driver when selected.

## Control Flow
- Kbuild expands each `obj-*` line based on the corresponding Kconfig tristate value.
- Built-in selections add objects to the built-in driver directory; module selections produce loadable modules according to the broader Kbuild flow.

## Dependencies
- Depends on `sources/linux/drivers/net/ethernet/seeq/Kconfig` for symbol definitions.
- Object files depend on their respective source/header pairs: `ether3.c`/`ether3.h` and `sgiseeq.c`/`sgiseeq.h`.

## Integration Points
- This Makefile is included by the parent Ethernet drivers Makefile when the SEEQ directory is traversed.
- The produced objects register their own expansion-card or platform drivers through module init macros.

## Risks
- No composite object grouping is used; each driver source must be self-contained for linking.
- If Kconfig dependencies drift from source includes, this Makefile will still try to compile architecture-specific files on invalid platforms.

## Test/Build Signals
- With `CONFIG_ARM_ETHER3=y/m`, Kbuild should compile `ether3.o`.
- With `CONFIG_SGISEEQ=y/m`, Kbuild should compile `sgiseeq.o`.
- With both symbols disabled, this directory contributes no objects.
