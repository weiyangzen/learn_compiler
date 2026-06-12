# Research: sources/linux/drivers/comedi/drivers/c6xdigio.c

## Purpose

This legacy Comedi driver supports the Mechatronic Systems C6x_DIGIO DSP daughter card through a small I/O register block. It exposes two PWM outputs and two encoder/counter inputs using manual register handshakes rather than a bus-specific discovery framework.

## Important APIs/Data Structures

- `c6xdigio_chk_status()` polls the status register until the handshake bit changes to the expected phase or times out with `-EBUSY`.
- `c6xdigio_write_data()` writes one command/data byte and then waits for the status handshake to complete.
- `c6xdigio_pwm_write()` serializes a PWM value into several two-bit transfers for a selected channel.
- `c6xdigio_encoder_read()` performs the inverse operation, issuing an encoder-read command and collecting successive 3-bit fragments into a 24-bit value.
- Subdevice entry points are `c6xdigio_pwm_insn_write()`, `c6xdigio_pwm_insn_read()`, and `c6xdigio_encoder_insn_read()`.
- `c6xdigio_attach()` is a legacy attach function that takes the base address from `it->options[0]` instead of auto-discovering the hardware.
- Optional PnP participation is described by `c6xdigio_pnp_tbl` and `c6xdigio_pnp_driver`, but the Comedi device still depends on manual base-address configuration.

## Control Flow

- Module init registers the Comedi driver and then, if PnP support is enabled, registers a PnP helper for standard parallel-port IDs while explicitly tolerating PnP registration failure.
- `c6xdigio_attach()` validates the requested I/O base, allocates two subdevices, configures subdevice 0 as a writable PWM device and subdevice 1 as a readable counter device, and calls `c6xdigio_init()` to initialize PWM and reset encoders.
- PWM writes enter `c6xdigio_pwm_insn_write()`, clamp each requested value into the hardware-supported range, send it via `c6xdigio_pwm_write()`, and pack the two channel readback values into `s->state`.
- PWM reads are pure software readback through `c6xdigio_pwm_insn_read()`; the driver does not query hardware for the current PWM setting.
- Encoder reads enter `c6xdigio_encoder_insn_read()`, call `c6xdigio_encoder_read()` for each sample, and convert from the hardware’s two’s-complement representation into Comedi offset-binary form with `comedi_offset_munge()`.
- Module exit unregisters the optional PnP driver first and then the Comedi driver.

## Dependencies

- Legacy Comedi core via `<linux/comedi/comedidev.h>`.
- Kernel I/O, timing, PnP, scheduler, and module headers.
- Direct `inb/outb` style port access; no PCI/PCMCIA helper layer is involved.

## Integration Points

- The driver integrates with Comedi through the legacy `.attach` / `.detach` API, not the newer auto-attach bus helpers.
- User configuration must supply the base I/O address in the Comedi options array.
- PnP registration is only an auxiliary mechanism to activate printer-port resources; it does not replace the need for the explicit Comedi attach configuration.

## Risks

- The status-handshake protocol is entirely polling-based and tolerant only up to `C6XDIGIO_TIME_OUT`, so timing changes or slow hardware can surface as `-EBUSY`.
- PWM readback is cached in `s->state` rather than read from hardware, so it can diverge if the board is reset or modified externally.
- `c6xdigio_encoder_read()` and `c6xdigio_pwm_write()` ignore intermediate error returns from the lower-level handshake helpers, so some communication failures may be masked until values become obviously wrong.
- The code is explicitly marked with unknown status and old update history, which is a maintenance warning in itself.

## Test/Build Signals

- Build signal: the module should register through `comedi_driver_register()` and optionally `pnp_register_driver()`.
- Attach signal: providing a valid base address should create one PWM subdevice with 2 channels and one counter subdevice with 2 channels.
- Behavioral signal: PWM writes should be readable back through the software cache, and encoder reads should return 24-bit samples after offset munging.
- Failure signal: attach failures come from I/O-region validation, while runtime communication issues typically surface as polling timeouts in the handshake path.
