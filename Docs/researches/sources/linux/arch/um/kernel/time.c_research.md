# Research: sources/linux/arch/um/kernel/time.c

## Purpose
- Implements UML clockevents, clocksource, persistent-clock emulation, and the optional time-travel scheduler transport.

## Important APIs/Data Structures
- Notable file-scope state: `enum time_travel_mode time_travel_mode;`, `static bool time_travel_start_set;`, `static unsigned long long time_travel_start;`, `static unsigned long long time_travel_time;`, `static unsigned long long time_travel_shm_offset;`.
- Relevant macros or build constants: `time_travel_start_set`, `time_travel_start`, `time_travel_time`, `time_travel_ext_waiting`, `time_travel_add_event(e, time)`, `time_travel_del_event(e)`.
- Exported symbols/hooks: `EXPORT_SYMBOL_GPL(time_travel_mode);`, `EXPORT_SYMBOL_GPL(__time_travel_wait_readable);`, `EXPORT_SYMBOL_GPL(__time_travel_propagate_time);`, `EXPORT_SYMBOL(time_travel_ndelay);`, ....

## Control Flow
- Normal timer mode wires `um_setup_timer()`, `itimer_*()` callbacks, and `um_timer()` into the generic clockevent and clocksource framework.
- When time-travel support is enabled, a parallel event queue and optional external transport advance simulated time, consume broadcast/control messages, and deliver deferred IRQ events in timestamp order.

## Dependencies
- Direct includes reference: `<linux/clockchips.h>`, `<linux/init.h>`, `<linux/interrupt.h>`, `<linux/jiffies.h>`, `<linux/mm.h>`, `<linux/sched.h>`, `<linux/spinlock.h>`, `<linux/threads.h>`, ....
- This file sits on the kernel-facing side of UML and depends on Linux core subsystems plus the host adapter APIs exposed through `os.h`/SKAS helpers.

## Integration Points
- Hooks into generic clocksource/clockevents APIs and, when enabled, the external `um_timetravel` protocol.

## Risks
- The time-travel path mixes signal state, shared memory, and external message sequencing; mismatched ACK ordering or a backward timestamp triggers hard failure.
- The file is large and modeful, so compile-time feature combinations can hide branches from ordinary UML testing.
- Async signal context limits what is safe to do here, so reentrancy or masking mistakes can produce rare hangs or lost wakeups.
- Address-space synchronization bugs can leak stale mappings or turn host errors into guest memory corruption.

## Test/Build Signals
- The file is 1092 lines long, so build coverage should at least compile this translation unit in a UML-enabled configuration.
- Strong signals include working periodic and one-shot ticks, sane `sched_clock()` progression, and successful time-travel external handshake where configured.
