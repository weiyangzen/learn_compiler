# Research: sources/linux/drivers/media/pci/cx88/cx88-dvb.c

## Purpose

This file implements DVB/ATSC support for cx2388x boards using the shared cx8802 MPEG transport engine. It defines the videobuf2 transport-stream queue, attaches board-specific DVB frontends and tuners, manages I2C gate and bus arbitration for multi-function boards, registers DVB adapters, and participates in the cx8802 mini-driver acquire/release lifecycle.

## Important APIs/Data Structures

- `dvb_qops` defines queue setup, buffer prepare/finish/queue, start streaming, and stop streaming for MPEG transport buffers.
- `dvb_register()` is the central board switch that attaches demodulators, tuners, LNB controllers, and multi-frontend configurations based on `core->boardnr`.
- Frontend configuration structures cover many demodulators and tuners, including MT352, ZL10353, CX22702, OR51132, LGDT330X, NXT200X, CX24123, S5H1409/S5H1411, CX24116, STV0299, STV0288, STV0900, DS3000, TS2020, MB86A16, and tuner helpers.
- `cx88_dvb_bus_ctrl()` and `cx88_dvb_gate_ctrl()` coordinate access to transport hardware and I2C gates.
- `attach_xc3028()` and `attach_xc4000()` configure hybrid tuner attachments.
- Voltage/tone callback wrappers such as `kworld_dvbs_100_set_voltage()`, `geniatech_dvbs_set_voltage()`, `tevii_dvbs_set_voltage()`, and Samsung-specific functions implement board-specific satellite control.
- `cx8802_dvb_driver` registers this file as the cx8802 mini-driver for `CX88_MPEG_DVB`.

## Control Flow

- Module init registers the DVB mini-driver. Probe allocates configured frontend slots, initializes optional VP-3054 secondary I2C support when available, calls `dvb_register()`, and hooks the cx8802 device into the core.
- `dvb_register()` first validates I2C availability, gets frontend slot 1, sets default gate behavior, assigns `core->gate_ctrl`, and then enters a large board-number switch to attach the correct frontend/tuner chain.
- Multi-frontend boards allocate a second frontend, mark shared bus ownership, set frontend IDs, and install `ts_bus_ctrl` so active frontends negotiate hardware access.
- Streaming starts by acquiring cx8802 hardware, then starts cx8802 DMA on the active MPEG queue. Stop streaming cancels buffers, stops DMA, and releases hardware ownership.
- Acquire/release callbacks manipulate GPIO reset, bus tri-state, serial/parallel transport settings, and RF input selection for boards that share hardware between DVB, satellite, and Blackbird functions.
- Removal unregisters the DVB bus, deallocates frontends, cleans optional VP-3054 state, and unregisters from cx8802.

## Dependencies

- Local dependencies include `cx88.h`, `dvb-pll.h`, and `cx88-vp3054-i2c.h`.
- The file includes many DVB frontend and tuner headers from the include paths configured in the Makefile.
- Kernel dependencies include modules, device/filesystem support, kthreads, file helpers, and suspend-related headers.
- Media dependencies include V4L2 common APIs and videobuf2 DVB registration helpers.
- Kconfig dependencies select `VIDEOBUF2_DVB` and, when autoselect is enabled, the frontend/tuner modules used by the board switch.

## Integration Points

- The cx8802 framework provides shared MPEG transport DMA and hardware ownership arbitration.
- The cx88 core provides board identity, I2C adapter, gate control pointer, tuner callbacks, previous voltage callback storage, GPIO/MMIO access, and DVB device pointer.
- V4L2 tuner subdevices can be put into standby during DVB registration to reduce interference.
- DVB userspace integrates through adapters and frontends registered by `vb2_dvb_register_bus()`.
- Hybrid boards integrate analog and digital tuner paths through XC3028/XC4000/XC5000 attachment and shared I2C gate decisions.
- VP-3054 support adds a secondary GPIO-backed I2C bus for specific MT352 boards when `CONFIG_VIDEO_CX88_VP3054` is enabled.

## Risks

- The board switch is broad and hardware-specific. A wrong attach address, config structure, GPIO sequence, or transport setting can break one card while others still work.
- Optional frontend modules may be absent in non-autoselect builds, causing runtime attach failures even when the cx88 DVB module loads.
- Multi-frontend arbitration must keep `active_fe_id`, gate selection, reset GPIOs, and TS serial/parallel settings synchronized.
- Several boards override frontend operation callbacks such as `set_voltage`, `set_tone`, and tuner ops. Losing the saved previous callback or installing the wrong wrapper can break satellite control.
- Error paths must clear `core->gate_ctrl` and deallocate all frontends; partial attach failures are common because many boards try fallback demodulators.

## Test/Build Signals

- Build signal: `CONFIG_VIDEO_CX88_DVB` with `CONFIG_VIDEO_CX88_MPEG` should compile this file and link videobuf2 DVB plus selected frontend/tuner symbols.
- Probe signal: supported boards should attach at least one DVB frontend; unsupported or missing-subdriver cases print frontend initialization errors.
- Runtime signal: DVB scan/tune, transport stream reads, and repeated stream start/stop exercise queue operations and cx8802 DMA acquisition.
- Multi-frontend signal: HVR3000/HVR4000-style boards should switch between DVB-S/S2 and DVB-T frontends without losing I2C or TS bus control.
- Configuration signal: DNTV Live DVB-T Pro should report missing VP-3054 support if built without the relevant option.
