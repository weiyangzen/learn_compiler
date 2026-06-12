# Research: sources/linux/drivers/media/test-drivers/vivid/vivid-radio-tx.c

## Purpose
`vivid-radio-tx.c` implements vivid radio transmitter write/poll operations and modulator ioctls, primarily for RDS block output and transmitter capability/state reporting.

## Important APIs/Data Structures
Exports include `vivid_radio_tx_write()`, `vivid_radio_tx_poll()`, `vidioc_g_modulator()`, and `vidioc_s_modulator()`. It uses `struct v4l2_rds_data`, `struct v4l2_modulator`, `struct vivid_rds_gen`, and transmitter fields in `struct vivid_dev`.

## Control Flow
Write rejects control-mode RDS, validates block-sized writes, serializes one RDS owner filehandle, waits for block timing unless nonblocking, copies user RDS blocks, and, when RX/TX RDS loopback is active, stores valid blocks into the shared generator buffer. Poll always reports writable plus control poll bits. Modulator get reports ranges/capabilities and current subchannels; set validates subchannel mask and stores it.

## Dependencies
It depends on delay/signal APIs, V4L2 common/event/dv-timings, vivid core, controls, and radio common definitions.

## Integration Points
RX RDS loopback reads blocks written here from `dev->rds_gen.data`. Control callbacks in `vivid-ctrls.c` choose block I/O vs control mode and update device capabilities.

## Risks
Only one writer filehandle owns block I/O at a time. Invalid/error RDS blocks are ignored for loopback. The accepted TX subchannel mask `~0x13` is compact and should remain aligned with V4L2 tuner subchannel bits.

## Test/Build Signals
Runtime tests should cover control-mode rejection, nonblocking write `-EWOULDBLOCK`, RDS loopback visibility on RX, modulator capability reporting, and validation of invalid subchannel masks.
