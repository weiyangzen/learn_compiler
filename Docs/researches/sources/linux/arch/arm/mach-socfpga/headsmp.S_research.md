# Research: sources/linux/arch/arm/mach-socfpga/headsmp.S

## Purpose
This assembly file provides the secondary CPU trampoline copied to address 0 on SoCFPGA systems. CPU1 fetches from zero after reset, and this code redirects it to the kernel’s real secondary startup routine through a firmware-populated pointer.

## Important APIs/Data Structures
The main exported symbols are `secondary_trampoline` and `secondary_trampoline_end`. The trampoline uses the global `socfpga_cpu1start_addr` to locate a system-manager register that in turn holds the real `secondary_startup` address.

## Control Flow
Execution starts at address 0, calculates the physical address of `socfpga_cpu1start_addr`, loads the system-manager register offset from it, fetches the branch target from that register, fixes endianness on BE8 builds, and branches there. There is no looping or fallback path.

## Dependencies
It depends on `socfpga.c` setting `socfpga_cpu1start_addr`, `platsmp.c` copying the trampoline to low memory, and the generic ARM `secondary_startup` symbol being written into the chosen system-manager location before reset release.

## Integration Points
This file is the assembly half of the SMP bring-up path driven by `platsmp.c`. Its start/end symbols are also used to size the copy operation into low memory.

## Risks
The design assumes physical RAM starts at 0 and that CPU1 always vectors to address 0, which the comments call out as platform-specific. If firmware or memory mapping differs, the trampoline logic breaks completely.

## Test/Build Signals
Build signals include successful assembly and linkage of the exported symbols. Runtime confirmation is that the non-boot CPU exits reset and reaches the kernel secondary startup path.
