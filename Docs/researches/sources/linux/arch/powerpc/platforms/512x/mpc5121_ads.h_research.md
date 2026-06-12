# Research: sources/linux/arch/powerpc/platforms/512x/mpc5121_ads.h

## Purpose
This header exposes the ADS board-specific CPLD entry points to other 512x platform code.

## Important APIs/Data Structures
It declares `mpc5121_ads_cpld_map()` and `mpc5121_ads_cpld_pic_init()`. There are no local data structures; the file is a narrow interface contract.

## Control Flow
There is no executable control flow here. The call sequence is defined by consumers: board setup maps CPLD registers first, then IRQ setup initializes the CPLD PIC.

## Dependencies
Depends on the implementation in `mpc5121_ads_cpld.c` and on callers in `mpc5121_ads.c`.

## Integration Points
Acts as the compile-time boundary between the ADS board file and the CPLD interrupt controller implementation.

## Risks
Because the interface is tiny, any signature drift between declaration and implementation would break the board build quickly. It also codifies an ordering dependency that is not enforced by the type system.

## Test/Build Signals
Build success requires the header to match the CPLD implementation and the ADS board file. There are no runtime signals from this header alone.
