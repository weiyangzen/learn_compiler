# Research: sources/linux/drivers/mfd/si476x-i2c.c

## Purpose
This file is the I2C MFD core for Silicon Labs Si4761/Si4764/Si4768 radio tuner chips. It manages regulators, optional reset GPIO, IRQ or polling status delivery, RDS FIFO buffering, revision detection, and registration of radio and optional codec children.

## Important APIs/Data Structures
Exported helpers include `si476x_core_start()`, `si476x_core_stop()`, `si476x_core_set_power_state()`, `si476x_core_i2c_xfer()`, feature predicates such as `si476x_core_has_am()`, and power-state predicates. The probe allocates `struct si476x_core`, initializes its regmap, waitqueues, locks, kfifo, work items, regulators, and cells.

## Control Flow
Probe requires platform data, obtains reset GPIO and pinmux/power parameters, gets four regulators, initializes command/tuning waitqueues and the RDS FIFO, requests an IRQ or sets up polling, determines the chip ID from I2C ID data, powers up temporarily to run FUNC_INFO and set `core->revision`, then registers the radio child and optionally the codec child. Startup enables reset/IRQ or polling, sends POWER_UP, configures pinmux, and enables interrupt sources. Stop powers down softly or through reset and disables IRQ/polling.

## Dependencies
The driver depends on I2C, regulator bulk APIs, legacy GPIO APIs, kfifo, workqueues, waitqueues, MFD core, and the command helpers in `si476x-cmd.c`. It also relies on platform data rather than OF parsing.

## Integration Points
I2C IDs are `si4761`, `si4764`, and `si4768`. The primary child is `si476x-radio`; `si476x-codec` is added only when the chip and pinmux support digital audio and `CONFIG_SND_SOC_SI476X` is enabled. Status events wake command waiters, tuning waiters, and RDS readers.

## Risks
The driver rejects devices without platform data, limiting DT-only use. `si476x_core_i2c_xfer()` uses a static I/O error counter shared across devices. GPIO handling uses non-devm request/free. Power-state transitions can mark the device inconsistent if regulator or stop operations fail. Polling mode has shallower RDS FIFO depth and timing-sensitive CTS handling.

## Test/Build Signals
Build coverage includes Si476x MFD, command API, regulator, and optional codec support. Runtime signals include regulator enable/disable sequencing, reset/IRQ or polling operation, revision detection, radio child registration, RDS FIFO drain wakeups, and clean removal that pronounces the core dead and frees FIFO/GPIO resources.
