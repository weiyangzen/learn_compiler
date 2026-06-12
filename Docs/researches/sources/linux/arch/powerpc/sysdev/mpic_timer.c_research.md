# Research: sources/linux/arch/powerpc/sysdev/mpic_timer.c

## Purpose
Implements a programmable MPIC timer service for Freescale global-timer blocks, including single-timer allocation, optional cascaded timers for longer intervals, and resume-time reprogramming of timer-group control registers.

## Important APIs/Data Structures
The exported APIs are `mpic_request_timer()`, `mpic_free_timer()`, `mpic_start_timer()`, `mpic_stop_timer()`, and `mpic_get_remain_time()`. Important structures are `struct timer_group_priv`, `struct mpic_timer`, `struct cascade_priv`, and `struct timer_regs`. Global state is the linked list `timer_group_list`.

## Control Flow
At `subsys_initcall` time `mpic_timer_init()` scans for `fsl,mpic-global-timer` nodes and calls `timer_group_init()` for each. That init path allocates group-private state, maps timer registers and the optional group TCR, discovers timer frequency and available IRQ ranges, marks idle timers, and enables the global clock divider. Runtime allocation begins with `mpic_request_timer()`, which converts the requested `time64_t` interval into ticks, chooses either a single timer or a supported cascade pair, programs base-count/current-count registers, and requests the IRQ for the caller-provided handler. Start/stop and remaining-time APIs manipulate or read the group registers directly, while `mpic_free_timer()` stops hardware, frees the IRQ, and returns the timer or cascade pair to the idle pool.

## Dependencies
Depends on OF address/IRQ/property parsing, generic IRQ registration, MMIO accessors, the Freescale SoC clock helper in `fsl_soc.h`, and syscore ops for resume.

## Integration Points
This file turns MPIC timer hardware into a higher-level allocator for other kernel code needing hardware-timed callbacks on supported Freescale systems.

## Risks
Only specific cascade pairings are supported, and long intervals require a global-timer capable group. `mpic_request_timer()` calls `mpic_free_timer()` on IRQ request failure, which assumes the partially initialized handle is safe to tear down. There is no suspend snapshot of active timer counts; resume only reapplies the divider configuration.

## Test/Build Signals
There are no self-tests. Runtime confidence comes from successful node discovery, timer allocation, and observed IRQ callbacks at the requested interval.
