# Research: sources/linux/drivers/media/usb/pvrusb2/pvrusb2-encoder.c

## Purpose
Implements CX23416 MPEG encoder command/configuration support for PVRUSB2. It wraps FX2 memory/register requests into the mailbox protocol expected by the encoder and coordinates with the `cx2341x` helper library.

## Important APIs/Data Structures
- `pvr2_encoder_write_words()` and `pvr2_encoder_read_words()` access encoder mailbox memory via FX2 commands.
- `pvr2_encoder_cmd()` implements the cx2341x-compatible mailbox callback.
- `pvr2_encoder_vcmd()` is a variadic convenience wrapper.
- Public APIs are `pvr2_encoder_adjust()`, `pvr2_encoder_configure()`, `pvr2_encoder_start()`, and `pvr2_encoder_stop()`.
- Mailbox flags include `IVTV_MBOX_FIRMWARE_DONE`, `IVTV_MBOX_DRIVER_DONE`, and `IVTV_MBOX_DRIVER_BUSY`.

## Control Flow
Configuration prepares hardware-specific miscellaneous encoder commands, sets dimensions/standard/port fields, programs vsync/event/VBI settings, applies cx2341x controls, and initializes input. Start unmasks interrupts, optionally mutes video for radio, and issues `CX2341X_ENC_START_CAPTURE`. Stop masks interrupts and issues `CX2341X_ENC_STOP_CAPTURE`. Mailbox command execution writes request words, marks the mailbox busy/done, polls for firmware completion with retry behavior, copies returned arguments, and clears the mailbox.

## Dependencies
Uses PVRUSB2 FX2 command constants, hardware send/register helpers, cx2341x encoder APIs/constants, timers, locks, and trace macros.

## Integration Points
Called by the hardware streaming/control path when analog MPEG/VBI capture is configured or started/stopped. `cx2341x_update()` uses `pvr2_encoder_cmd()` as its firmware transport.

## Risks
Encoder timeouts mark `state_encoder_ok` false and require firmware reload/reinitialization. Mailbox chunk sizes are firmware-limited and must not drift. Hardware-specific magic commands are partly empirical and differ by decoder type.

## Test/Build Signals
Runtime signals include successful encoder configure/start/stop, no repeated timeout warnings, correct control propagation from cx2341x, and valid MPEG/VBI capture after input changes or signal loss.
