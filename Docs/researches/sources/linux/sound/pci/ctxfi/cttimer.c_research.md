# Research: sources/linux/sound/pci/ctxfi/cttimer.c

## Purpose
This file implements period notification timing for ctxfi PCM streams. It can use either Linux system timers per stream or the native X-Fi hardware interval timer shared across streams.

## Important APIs and Data Structures
`struct ct_timer_ops` abstracts timer backends. `struct ct_timer_instance` tracks one PCM stream's timer state, current position, period countdown, and list membership. `struct ct_timer` manages global timer state, ATC pointer, instance lists, and native timer reprogramming state. Public APIs are `ct_timer_new()`, `ct_timer_free()`, `ct_timer_instance_new()`, `ct_timer_instance_free()`, `ct_timer_prepare()`, `ct_timer_start()`, and `ct_timer_stop()`.

## Control Flow
With system timers, each instance schedules a `timer_list` based on period size and rate, polls the PCM pointer, calls the stream interrupt callback when a period boundary is crossed, and reschedules. With native X-Fi timers, instances are placed on a running list; the global IRQ handler computes elapsed wallclock ticks, marks instances needing period updates, rearms hardware for the nearest next boundary, and calls elapsed callbacks outside the global lock.

## Dependencies
The file depends on `ctatc.h`, `cthardware.h`, `cttimer.h`, Linux timers/spinlocks/math helpers, module parameters, and ALSA PCM APIs. Native mode depends on hardware callbacks `set_timer_irq`, `set_timer_tick`, and `get_wc`.

## Integration Points
`ctpcm.c` creates one timer instance per opened PCM substream. `cthw20k2.c` provides the native timer callbacks and IRQ path, while `ct_timer_new()` installs `hw->irq_callback` when native timing is used.

## Risks
Timing correctness depends on lock ordering, period-boundary math, and careful IRQ reprogramming. `use_system_timer` changes behavior globally. Native timer mode uses shared lists and flags; missed reprogramming can cause delayed or excessive period callbacks. System timer mode polls pointers and adds a small safety offset to avoid overruns.

## Test and Build Signals
Build signals include successful compilation with timer and ALSA APIs. Runtime signals include regular PCM period interrupts, no underruns/overruns attributable to timer drift, clean open/close without active timers, and correct operation with `use_system_timer` both false and true.
