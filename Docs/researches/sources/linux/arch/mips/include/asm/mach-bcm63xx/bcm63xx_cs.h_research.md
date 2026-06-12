# Research: sources/linux/arch/mips/include/asm/mach-bcm63xx/bcm63xx_cs.h

## Purpose
This header exposes the BCM63xx chip-select configuration API. It lets platform code set base addresses, timing, generic flags, and enable state for external chip-select windows.

## Important APIs/Data Structures
There are no structs. The API consists of `bcm63xx_set_cs_base()`, `bcm63xx_set_cs_timing()`, `bcm63xx_set_cs_param()`, and `bcm63xx_set_cs_status()`.

## Control Flow
Board or bus setup code selects a chip-select, programs its address/size, applies timing parameters, sets any mode flags, and finally enables or disables the window. These calls are likely sequenced during flash, PCMCIA, or other external-bus initialization.

## Dependencies
The header uses `u32` and therefore assumes the normal Linux type headers are already available through includers. It also depends on an implementation that knows the underlying memory-controller registers for the active BCM63xx CPU.

## Integration Points
It integrates with board setup, external flash/device mapping, and any subsystem using the BCM63xx external memory interface. It complements `bcm63xx_io.h` and `bcm63xx_cpu.h`, which provide the MMIO context needed by the implementation.

## Risks
Timing and base-window programming are high-impact operations: misconfiguration can make external devices unreachable or unstable. The API is also low-level and untyped beyond integers, so there is little compile-time protection against invalid flag or timing combinations.

## Test/Build Signals
Build validation is straightforward. Runtime signals are successful access to external devices behind the configured chip-selects and stable operation under sustained traffic.
