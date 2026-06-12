# Research: sources/linux/drivers/media/pci/bt8xx/dvb-bt8xx.h

## Purpose
Defines the private state shared by the Bt8xx DVB source file and includes the frontend, tuner, DVB, bttv, and synchronization declarations needed by that driver.

## Important APIs/Data Structures
The central structure is `struct dvb_bt8xx_card`. It contains a mutex and feed count, card name, `struct dvb_adapter`, bt878 pointer, bttv index, demux/dmxdev/frontends, GPIO and IRQ configuration words, I2C adapter, DVB network state, and active `struct dvb_frontend *fe`.

## Control Flow
This header has no executable control flow. Its fields drive the lifecycle in `dvb-bt8xx.c`: allocation during probe, population during board setup, mutation during feed start/stop and workqueue filtering, and teardown during remove.

## Dependencies
Includes Linux I2C and mutex headers, DVB adapter/network APIs, bttv declarations, and multiple frontend/tuner configuration headers. Those inclusions make the C file able to instantiate frontend config structures directly.

## Integration Points
`struct dvb_bt8xx_card` is the bridge between bttv/bt878 hardware state and the DVB core. The `fe` and `dvb_adapter` members are used by frontend registration, while `bt`, `bttv_nr`, `gpio_mode`, `op_sync_orin`, and `irq_err_ignore` bind to Bt878/Bttv hardware control.

## Risks
The header exposes many subsystem-specific fields in one private struct, so changes to DVB, bt878, or frontend APIs can force updates in the implementation. Frontend headers are included directly instead of being hidden behind smaller declarations, increasing compile-time coupling.

## Test/Build Signals
Successful compilation of `dvb-bt8xx.c` is the main signal. Any missing frontend headers or incompatible DVB/bttv structure changes will surface as compile errors in this header's users.
