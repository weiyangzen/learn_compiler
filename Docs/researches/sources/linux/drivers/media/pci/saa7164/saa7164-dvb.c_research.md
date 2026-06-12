# Research: sources/linux/drivers/media/pci/saa7164/saa7164-dvb.c

## Purpose
This file provides DVB frontend attachment, TS DMA setup, and DVB core registration for SAA7164 transport-stream ports. It turns board-specific demodulator/tuner combinations into DVB adapters and connects completed TS DMA buffers to the kernel demux.

## Important APIs/data structures
- `saa7164_dvb_register()` selects the demod/tuner stack for a board and port, then calls internal `dvb_register()`.
- `saa7164_dvb_unregister()` tears down DMA buffers, I2C clients, frontend, demux, dmxdev, network, and adapter state.
- `saa7164_dvb_start_feed()` and `saa7164_dvb_stop_feed()` are DVB demux callbacks that start or stop hardware when the feed count crosses zero.
- `dvb_register()` allocates SAA7164 DMA buffers, registers the DVB adapter/frontend/demux/dmxdev/frontends, and initializes `dvb_net`.
- Board configs cover TDA10048/TDA18271, S5H1411/TDA18271, LGDT3306A/SI2157, and SI2168/SI2157 combinations.

## Control flow
Registration first switches on `dev->board` and `port->nr` to attach frontends through either legacy `dvb_attach()` or I2C client device creation. If a frontend exists, `dvb_register()` verifies firmware-provided `BARLocation`, sets TS streaming parameters for 188-byte packets and `SAA7164_TS_NUMBER_OF_LINES`, allocates one DMA buffer per firmware buffer slot, and wires up DVB demux plumbing. Feed start locks `dvb->lock`, increments `feeding`, and transitions firmware state through acquire, pause, and run on the first feed. Feed stop decrements `feeding` and transitions pause, acquire, stop when the last feed is gone.

## Dependencies
The file depends on `saa7164.h`, internal buffer and firmware API helpers, and media frontend/tuner drivers `tda10048`, `tda18271`, `s5h1411`, `lgdt3306a`, `si2168`, and `si2157`. It uses DVB adapter, frontend, demux, dmxdev, and network APIs plus I2C dynamic client/module ownership helpers.

## Integration points
`saa7164-core.c` calls `saa7164_dvb_register()` for TS ports enabled by the board table and calls unregister on removal. TS interrupts in core call `dvb_dmx_swfilter_packets()` against `port->dvb.demux`. Analog encoder frequency changes in `saa7164-encoder.c` access the paired TS port frontend tuner ops for analog parameter setting.

## Risks
Frontend attach code has multiple manual cleanup branches and can leak or leave stale `port->i2c_client_*` pointers if mid-attach errors change. `saa7164_dvb_stop_feed()` decrements `feeding` without an explicit underflow guard. State transition checks accept `SAA_ERR_ALREADY_STOPPED` even for acquire/pause/run stages, which may hide unexpected firmware states. Failure paths in `dvb_register()` do not deallocate DMA buffers allocated before adapter registration failure.

## Test/build signals
Build requires DVB core and selected frontend/tuner modules. Runtime success is visible through DVB adapter/frontend registration and lack of "Frontend initialization failed" or `dvb_*_init failed` logs. Feed tests should open a DVB device, start section or TS filtering, verify hardware transitions to running, and confirm TS packets arrive through demux without repeated DMA or transition errors.
