# Research: sources/linux/arch/sparc/include/asm/obio.h

## Purpose
Maps key sun4d OBIO physical address regions and exposes inline helpers for bus-watcher and cache-controller interrupt/timer control.

## Important APIs/Data Structures
- Address layout macros for CSR/ECSR spaces, bus watcher, boot bus, and cache controller registers.
- Status and interrupt mask constants like `BW_CTRL_USER_TIMER` and `BB_STAT2_*`.
- Inline helpers `bw_get_intr_mask`, `bw_clear_intr_mask`, `bw_get_prof_limit`, `bw_set_prof_limit`, `bw_get_ctrl`, `bw_set_ctrl`, `cc_get_ipen`, `cc_set_iclr`, `cc_get_imsk`, `cc_set_imsk`, `cc_get_imsk_other`, `cc_set_imsk_other`, and `cc_set_igen`.

## Control Flow
Low-level platform code composes OBIO addresses with the macros here, then performs ASI-based loads/stores through the inline helpers to inspect or modify interrupt masks, timers, and generated interrupts.

## Dependencies
- Includes `asm/asi.h`.

## Integration Points
Sun4d interrupt controller management, profiling timer setup, boot-bus monitoring, and cross-CPU cache-controller interrupts depend on this header.

## Risks
The header hardcodes unusual high physical address encodings for sun4d. A bad shift/base calculation would target the wrong device block.

## Test/Build Signals
Build signal is successful sun4d low-level platform compilation. Runtime signals are correct interrupt mask control and profiling timer behavior.
