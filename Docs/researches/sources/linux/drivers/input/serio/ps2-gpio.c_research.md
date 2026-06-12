# Research: sources/linux/drivers/input/serio/ps2-gpio.c

## Purpose
`ps2-gpio.c` implements a GPIO bit-banged PS/2 serio bus. It samples clock/data GPIOs on interrupts for receive and optionally drives open-drain GPIOs for host-to-device writes.

## Important APIs/data structures
`struct ps2_gpio_data` stores device, serio, mode, clock/data GPIO descriptors, write enable, IRQ, timing timestamps, RX bit state, and TX bit state including completion, mutex, and delayed work. Constants define PS/2 frame bit positions, ACK/NACK values, resend command, and timing windows.

## Control flow
Probe requests open-drain GPIOs, rejects GPIOs that can sleep, obtains an IRQ with `IRQF_NO_THREAD | IRQF_NO_AUTOEN`, initializes serio callbacks and TX state, and registers the port. Open enables the IRQ; close flushes TX work and disables it. RX IRQs validate timing, start/stop/parity bits, assemble data bytes, emit `serio_interrupt()`, and request resend on errors. TX starts by pulling clock low, schedules delayed work to release clock and pull data low, then IRQ edges clock out data/parity/stop and wait for device ACK.

## Dependencies
The driver depends on GPIO consumer APIs, platform/OF matching (`"ps2-gpio"`), IRQs, workqueues, completions, mutexes, jiffies, ktime, and the serio core.

## Integration points
Device-tree or platform properties provide `data`, `clk`, and optional `write-enable`. Upper PS/2 drivers see one `SERIO_8042` port. The IRQ must be tied to PS/2 clock falling edges for timing to work.

## Risks
PS/2 timing is tight; slow GPIO controllers are explicitly rejected, but interrupt latency can still cause missed clocks. Error recovery sends `RESEND`, which requires write support. TX from non-task context cannot wait for completion. Spurious IRQ filtering depends on timestamp thresholds.

## Test/build signals
Build with GPIO, platform, OF, and serio support. Runtime success includes successful GPIO/IRQ acquisition, enabled IRQ on open, valid received frames without parity/timeout logs, and completed TX when write-enable is set.
