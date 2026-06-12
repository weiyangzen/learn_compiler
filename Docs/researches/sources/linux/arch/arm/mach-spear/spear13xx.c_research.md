# Research: sources/linux/arch/arm/mach-spear/spear13xx.c

## Purpose
This file provides SPEAr13xx family-common support for static IO mappings, L2 cache initialization, clock setup, and timer initialization. It is the foundational shared implementation reused by specific SPEAr13xx machine descriptors.

## Important APIs/Data Structures
Important routines are `spear13xx_l2x0_init()`, `spear13xx_map_io()`, `spear13xx_timer_init()`, and the private `spear13xx_clk_init()`. The `spear13xx_io_desc[]` map table statically maps the main peripheral groups, A9 subsystem, and L2 cache controller.

## Control Flow
Map-IO installs the static MMIO windows. Timer init first selects the correct clock topology by calling `spear13xx_clk_init()` based on machine compatibility, acquires the GPT clock and its `"osc_24m_clk"` parent, reparents the timer to that clock, then invokes `spear_setup_of_timer()` and `timer_probe()`. L2 init optionally configures prefetch and latency registers before calling `l2x0_init()`.

## Dependencies
It depends on DT compatibility checks, clock framework functions, family-specific clock init helpers declared elsewhere, L2X0 support, and the address definitions in `spear.h`. It is shared only by SPEAr13xx and assumes that family’s MMIO layout.

## Integration Points
Machine descriptors `spear1310.c` and `spear1340.c` both rely on this file for most low-level setup. SMP code in `platsmp.c` also depends on address constants and shared family assumptions established here.

## Risks
Clock-parent selection and L2 configuration are both high-impact platform operations; wrong settings can destabilize timekeeping or the memory subsystem. The compatibility-based clock init also means unknown machines fall into an error path that may still let later code proceed incorrectly.

## Test/Build Signals
Build signals include successful linkage with clock, L2X0, and timer infrastructure. Runtime validation is correct timer frequency, stable cache behavior, and successful boot across SPEAr13xx boards.
