# Research: sources/linux/arch/arm/mach-rockchip/core.h

## Purpose
Provides the tiny shared interface between Rockchip SMP assembly and C code.

## Important APIs/Data Structures
- Declares `rockchip_secondary_trampoline` and `rockchip_secondary_trampoline_end`, the SRAM trampoline bounds copied by the SMP setup code.
- Declares `unsigned long rockchip_boot_fn`, the runtime-filled word that the trampoline loads into `pc`.

## Control Flow
No flow is implemented here. The declarations are consumed by `headsmp.S` and `platsmp.c`, where the trampoline is copied into SRAM and the boot target physical address is filled in before secondary wakeup.

## Dependencies
Local-only header with no extra includes; it exists solely to keep the C and assembly pieces synchronized.

## Integration Points
Used by `platsmp.c` during SRAM preparation and by `headsmp.S` as the symbol layout contract.

## Risks
Because the interface is just raw symbols, any mismatch between declared intent and assembly layout can break all secondary-CPU bring-up.

## Test/Build Signals
Compile/link correctness and successful secondary boot are the practical checks.
