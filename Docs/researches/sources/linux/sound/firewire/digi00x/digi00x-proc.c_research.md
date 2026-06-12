# Research: sources/linux/sound/firewire/digi00x/digi00x-proc.c

## Purpose

Creates Digi00x ALSA procfs diagnostics under the card's `firewire` node, focused on optical mode, sampling rate, clock source, and external-clock status.

## Important APIs and Data Structures

The main entry point is `snd_dg00x_proc_init()`. `proc_read_clock()` prints human-readable clock state, and `get_optical_iface_mode()` reads `DG00X_OFFSET_OPT_IFACE_MODE`. It uses Digi00x clock and optical enums from `digi00x.h`.

## Control Flow

Initialization creates a `firewire` proc directory and a `clock` text node. When read, the node queries optical mode, local rate, clock source, and, for non-internal clocks, external detection and external sample rate before printing the fields.

## Dependencies

Depends on ALSA info APIs, Digi00x register offsets, and stream query helpers in `digi00x-stream.c`. All device communication goes through `snd_fw_transaction()` via those helpers or a direct register read.

## Integration Points

Integrates with ALSA card proc cleanup, which removes entries when the card disconnects. It is diagnostic only and does not mutate stream state.

## Risks

Register values are used as indexes into fixed label arrays; the underlying stream helpers validate clock/rate values, but optical mode is only masked to one bit. Failed reads produce partial or empty output rather than explicit errors.

## Test and Build Signals

Build signal is successful compilation with `CONFIG_SND_PROC_FS`. Runtime signal is readable `/proc/asound/card*/firewire/clock` content across internal and external clock configurations.
