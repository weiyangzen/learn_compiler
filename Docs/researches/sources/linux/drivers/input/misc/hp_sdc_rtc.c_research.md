# Research: sources/linux/drivers/input/misc/hp_sdc_rtc.c

## Purpose

This legacy module provides HP i8042 SDC plus MSM-58321 battery-backed RTC support. Despite living under input misc, it does not register an input device; it registers an SDC timer IRQ and exposes RTC/timer state through `/proc/driver/rtc`.

## Important APIs/Data Structures

The file uses `hp_sdc_transaction`, SDC command/action constants, and `hp_sdc_enqueue_transaction()` to communicate with SDC firmware. `i8042tregs` serializes timer-register transactions. `hp_sdc_rtc_do_read_bbrtc()` builds a transaction sequence to read BCD BBRTC registers. `hp_sdc_rtc_read_i8042timer()` reads i8042 timer registers after issuing a load command.

Proc output is implemented by `proc_create_single()` and `seq_file`. Module lifetime uses `module_init()` and `module_exit()`.

## Control Flow

Initialization optionally checks HP300 machine type for m68k, initializes the semaphore, requests the SDC timer IRQ, creates `/proc/driver/rtc`, and logs module load. Exit removes the proc entry, releases the timer IRQ, and logs unload.

BBRTC reads issue repeated SDC transactions, sleep on a per-read semaphore, reject apparent missing hardware, and decode BCD-like nibbles into `struct rtc_time`. Because the MSM-58321 has no read latch, `hp_sdc_rtc_read_bbrtc()` reads twice and compares, retrying up to five times for a stable value. The i8042 timer helpers read real-time, handshake, match/alarm, delay, and cycle timers and convert 10 ms ticks to `timespec64`.

## Dependencies

The module depends on HP SDC infrastructure, semaphores, procfs, seq_file, RTC time structures, and module infrastructure. It is HP platform-specific and uses architecture/platform checks for HP300 on m68k.

## Integration Points

The visible interface is `/proc/driver/rtc`, where BBRTC and several i8042 timer values are displayed. It integrates with the HP SDC timer interrupt registration through `hp_sdc_request_timer_irq()` and `hp_sdc_release_timer_irq()`.

## Risks

The ISR is empty, so useful behavior comes from transaction completion rather than direct interrupt processing. Transaction failure returns `-1` rather than typed errno. Proc output defines many RTC feature fields as fixed yes/no values, not queried hardware state. The transaction buffers and index assumptions are brittle and depend on exact SDC response layout.

## Test/Build Signals

Build requires HP SDC headers and procfs. Runtime validation includes module load/unload, presence of `/proc/driver/rtc`, stable BBRTC double-read behavior, readable i8042 timer fields, and clean failure messages when BBRTC or SDC transactions are unavailable.
