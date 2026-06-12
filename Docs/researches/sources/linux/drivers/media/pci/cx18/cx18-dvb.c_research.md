# Research: sources/linux/drivers/media/pci/cx18/cx18-dvb.c

## Purpose
This file integrates cx18 transport-stream DMA with the Linux DVB framework. It registers DVB adapters/demuxes/frontends for supported boards, starts/stops TS DMA when DVB feeds are active, and attaches the correct demodulator/tuner stack per card.

## Important APIs/Data Structures
Public functions are `cx18_dvb_register()` and `cx18_dvb_unregister()`. Static feed callbacks are `cx18_dvb_start_feed()` and `cx18_dvb_stop_feed()`. Static frontend configuration structures cover s5h1409/mxl5005s, s5h1411/tda18271, zl10353/xc2028, and mt352 cases. `yuan_mpc718_mt352_init()` consumes `dvb-cx18-mpc718-mt352.fw`.

## Control Flow
Registration creates a DVB adapter, initializes demux and dmxdev, adds hardware and memory frontends, connects the hardware frontend, attaches board-specific demod/tuner hardware, registers the DVB frontend, enables the demux clock, initializes feed locking, and marks DVB enabled. Starting the first feed initializes firmware if needed, configures serial demux mode for HVR-1600 variants, sets stream streaming state, and starts the TS encode stream. Stopping the last feed stops TS DMA.

## Dependencies
It depends on DVB core APIs, Linux firmware, local stream/queue/GPIO/IO/card headers, demod/tuner drivers (`s5h1409`, `mxl5005s`, `s5h1411`, `tda18271`, `zl10353`, `mt352`, `xc2028`), and stream start/stop functions.

## Integration Points
The TS stream's mailbox DMA completion path sends completed MDLs to `dvb_dmx_swfilter()`. Stream setup/register code calls these public functions when a card advertises `CX18_HW_DVB`.

## Risks
Frontend attachment is card-specific and many boards use different I2C buses. The MPC718 MT352 path requires an extracted firmware blob with strict size constraints. Feed reference counting must stay balanced or TS DMA can remain running or stop too early.

## Test/Build Signals
Build depends on DVB frontend modules and firmware declarations. Runtime signals include `DVB Frontend registered`, successful adapter registration, frontend lock/tuning, TS data reaching demux filters, and clean unregister without dangling feeds.
