# Research: sources/linux/drivers/media/pci/saa7134/saa7134-dvb.c

## Purpose

`saa7134-dvb.c` implements DVB and ATSC support for saa7134 boards that expose digital TV through the shared MPEG/TS capture path. It selects and attaches demodulators, tuners, PLLs, LNB controllers, I2C gates, GPIO mode switches, firmware callbacks, and a vb2-backed DVB queue according to the detected board.

## Important APIs/Data Structures

- Module parameters are `antenna_pwr`, `use_frontend`, and DVB adapter numbering via `DVB_DEFINE_MOD_OPT_ADAPTER_NR(adapter_nr)`.
- Static frontend configuration objects cover MT352, TDA1004x/TDA827x, TDA10086, NXT200x, MT312/ZL10036/ZL10039, LGDT3305, TDA10048/TDA18271, LGS8Gxx, MB86A20S, ZL10353, QT1010, S5H1411, and related tuner maps.
- Helper callbacks include tuner init/sleep/set-params functions, I2C gate control wrappers, antenna power handling, firmware request forwarding, and special LNB voltage handlers.
- `dvb_init()` and `dvb_fini()` are exposed through `struct saa7134_mpeg_ops dvb_ops`.
- The file uses `struct vb2_dvb_frontend`, `struct vb2_queue`, `struct dvb_frontend`, and per-board `struct saa7134_dev` fields such as `frontends`, `ts_q`, `ts`, `i2c_adap`, `eedata`, and saved frontend operation pointers.

## Control Flow

When the DVB submodule loads, `dvb_register()` calls `saa7134_ts_register(&dvb_ops)`. The core invokes `dvb_init()` for devices whose board MPEG type is DVB. `dvb_init()` initializes one frontend list entry, sets TS buffer defaults, configures a vb2 DVB queue using `saa7134_ts_qops`, then enters a large board switch. Each case attaches a demodulator through `dvb_attach()`, optionally attaches tuner/LNB helpers, overrides frontend ops for gate, sleep, voltage, or tuner parameter behavior, and may toggle GPIOs to select digital mode.

After board-specific attachment, optional XC3028 attachment is performed for selected boards. The initialized frontend gets `saa7134_tuner_callback` as its callback and is registered with `vb2_dvb_register_bus()`, optionally including the media device. If registration succeeds, init/sleep/tuner-sleep methods are called to force firmware loading and return hybrid boards to analog mode. Failure releases the frontend list and vb2 queue.

`dvb_fini()` retrieves the frontend, applies board-specific shutdown workarounds, unregisters the DVB bus, and releases the vb2 queue. Module unload unregisters `dvb_ops` from the core MPEG registry.

## Dependencies

The file depends on the saa7134 core, register helpers, TS queue operations, DVB core, vb2 DVB helpers, I2C, firmware loading, tuner callback plumbing, and many demod/tuner driver headers. It also relies on board IDs and board metadata from the shared saa7134 board table, although this report does not inspect that table beyond references visible here.

## Integration Points

- Registered through `saa7134_ts_register()` and attached by the core when `saa7134_boards[dev->board].mpeg` matches `SAA7134_MPEG_DVB`.
- Uses `dev->i2c_adap` for all demod/tuner/LNB communication.
- Shares `dev->ts_q` and TS DMA hardware with other MPEG consumers through `saa7134_ts_qops`.
- Uses `vb2_dvb_register_bus()` to expose Linux DVB adapter/frontend/demux/DVR devices.
- Calls saa7134 GPIO and tuner callback helpers to switch board routing and analog/digital modes.

## Risks

- The board switch is broad and hardware-specific; small address, GPIO, gate, or op-override mistakes can break only one card family and be hard to detect without hardware.
- `use_frontend` multiplexes terrestrial and satellite paths for combo boards, but only one frontend is allocated despite comments noting missing multi-frontend support.
- Error handling after partial `dvb_attach()` chains can leak board-specific side effects such as GPIO mode changes or LNB state until device removal.
- Saved operation pointers in `dev` must match the frontend instance; wrong reuse across paths could call stale handlers.
- The source snapshot contains duplicated lines and duplicate `break`/comment fragments in this file, which are build or maintainability risks.

## Test/Build Signals

- Build signals include successful compilation with all referenced frontend/tuner modules configured as built-in or modules.
- Probe logs should show `dvb_init() allocating 1 frontend`, frontend attach success, and no `frontend initialization failed` messages.
- Runtime validation needs DVB scan/tune for representative DVB-T, DVB-S, ATSC, and ISDB-T boards, plus analog fallback after init/sleep on hybrid boards.
- Regression tests should cover `use_frontend=0` and `use_frontend=1` on combo boards and module load/unload ordering through `saa7134_ts_register()`.
