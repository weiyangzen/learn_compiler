# Research: sources/linux/drivers/counter/ti-ecap-capture.c

## Purpose
This driver exposes a TI eCAP block as a generic Counter capture device. It models a free-running timestamp counter, four capture-event registers, capture-input polarity settings, overflow accounting, and interrupt-driven capture/overflow events.

## Important APIs/Data Structures
- `struct ecap_cnt_dev` stores enable state, lock, functional clock, regmap, overflow counter, and suspend context.
- `ecap_cnt_capture_enable()/disable()` implement the start/stop sequence and IRQ mask programming.
- Signal extensions include clock frequency and a four-element polarity array for capture events.
- Count extensions include a four-element capture array, overflow count, ceiling, and enable.
- `ecap_cnt_watch_validate()` and `ecap_cnt_isr()` provide the Counter event integration.

## Control Flow
- `ecap_cnt_probe()` allocates a managed Counter device, enables the functional clock, maps MMIO through `regmap`, requests the IRQ, enables runtime PM, fills generic Counter metadata, and registers via `devm_counter_add()`.
- Count reads/writes and capture reads/writes are thin wrappers over the timestamp counter and capture registers, with explicit `u32` range checks on writes.
- `enable_write()` serializes state transitions with a mutex and calls `ecap_cnt_capture_enable()` or `_disable()`.
- The ISR checks event flags, pushes `COUNTER_EVENT_CAPTURE` for each capture event bit, increments `nb_ovf` and pushes `COUNTER_EVENT_OVERFLOW` for each capture channel on overflow, then clears the interrupt.
- Suspend disables active capture, snapshots the counter value and event mode, disables the clock, and resume restores the clock, event mode, and running state if necessary.

## Dependencies
- Depends on runtime PM, clocks, regmap-over-MMIO, platform IRQs, and the generic Counter core plus event queueing.
- Device Tree match is `compatible = "ti,am62-ecap-capture"`.

## Integration Points
- Integrates with `counter-chrdev.c` through `watch_validate()` and `counter_push_event()`.
- Uses generic Counter array extensions heavily: capture array on the count and polarity array on the input signal.
- The driver is a standalone platform leaf but depends on the Counter sysfs layer to expose its richer extension model.

## Risks
- Overflow handling pushes one overflow event per capture channel rather than a single global overflow record, which userspace must interpret correctly.
- Runtime PM is used around individual register accesses but simple helper paths do not inspect every return code, so failures may collapse into stale values.
- The enable state in software drives suspend/resume decisions; if hardware state changes unexpectedly outside the driver, restore behavior could diverge.

## Test/Build Signals
- Built as a platform driver with explicit sleep PM ops.
- Runtime signals include visible capture array attributes, signal polarity controls, overflow counts, and capture/overflow event delivery through the chrdev interface.
- There are no local tests; correct interrupt delivery and PM restore are the key behavioral checks.
