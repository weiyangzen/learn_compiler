# Research: sources/linux/drivers/media/pci/bt8xx/dvb-bt8xx.c

## Purpose
Implements the Bt8xx DVB adapter glue driver. It registers as a `bttv_sub_driver`, matches a bttv video core with its bt878 DMA core, configures board-specific GPIO/DMA modes, registers a DVB adapter/demux/net stack, attaches a board-specific frontend, and moves received transport stream blocks from bt878 DMA buffers into the DVB demux.

## Important APIs/Data Structures
Key entry points are `dvb_bt8xx_probe`, `dvb_bt8xx_remove`, `dvb_bt8xx_load_card`, `frontend_init`, `dvb_bt8xx_start_feed`, `dvb_bt8xx_stop_feed`, and `dvb_bt8xx_work`. `struct dvb_bt8xx_card` comes from `dvb-bt8xx.h` and stores the DVB adapter, demux, frontend handles, bttv/bt878 linkage, GPIO mode, I2C adapter, and feed count. Static frontend config objects cover MT352, ZL10353, SP887x, DST, CX24110, OR51211, NXT6000, and LGDT330x boards.

## Control Flow
Module init calls `bttv_sub_register`. Probe allocates the card, selects GPIO/op-sync/IRQ-ignore values by bttv board type, obtains the bttv PCI device, matches the bt878 core by PCI slot/subsystem identity, and calls `dvb_bt8xx_load_card`. Load registers the DVB adapter, initializes the demux and dmxdev, adds hardware and memory frontends, initializes DVB networking, initializes bt878 bottom-half work, and calls `frontend_init`. Feed start/stop increments or decrements `nfeeds` under a mutex and starts/stops bt878 DMA only around the first/last active feed. The workqueue drains completed bt878 blocks and calls either `dvb_dmx_swfilter` or `dvb_dmx_swfilter_204`.

## Dependencies
Depends on bttv and bt878 internals, Linux DVB core, I2C, firmware loading for some frontends, board IDs from bttv, and frontend/tuner modules included through `dvb-bt8xx.h`. It uses bttv GPIO helpers for reset, relay, and mode-control lines.

## Integration Points
The driver integrates upward with DVB userspace through adapter, demux, dmxdev, frontend, and dvb_net registration. It integrates downward with bt878 DMA through `bt878_start`, `bt878_stop`, `bh_work`, and DMA block metadata. It also coordinates with frontend modules via `dvb_attach` and with bttv through subdevice probe/remove callbacks.

## Risks
Board support relies on hard-coded GPIO masks and frontend-specific magic register sequences; a wrong board ID or variant can silently fail frontend attach. The bt878 match is O(n squared-style) but over a small card list. Error paths clean up staged DVB objects, but failures after `frontend_init` can leave a registered DVB adapter without a frontend if frontend attach fails. Feed accounting assumes balanced start/stop calls from the demux core.

## Test/Build Signals
Build coverage requires the Bt8xx DVB path, bttv, bt878, and the referenced frontend/tuner symbols. Runtime signals are probe messages, successful frontend registration, `/dev/dvb` node creation, feed start/stop behavior, and transport stream demux activity. Firmware-backed frontends should be tested with missing and present firmware.
