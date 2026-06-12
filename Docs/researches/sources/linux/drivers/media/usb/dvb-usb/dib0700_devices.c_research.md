# Research: sources/linux/drivers/media/usb/dvb-usb/dib0700_devices.c

## Purpose
This file is the board catalog and board-specific callback layer for DiBcom DiB0700 USB bridge based devices. It binds many USB product IDs to `struct dvb_usb_device_properties` entries, defines frontend/tuner attach functions, GPIO reset sequences, PID filter bridges, remote-control settings, stream endpoint layouts, and per-board demod/tuner configuration data.

## Important APIs/Data Structures
- `struct dib0700_adapter_state` stores saved frontend callbacks, optional frontend firmware, and operation tables for DiB7000P and DiB8000 demods.
- `dib0700_devices[]` is the exported property table consumed by the DiB0700 core driver; `dib0700_device_count` exposes its size.
- `dib0700_usb_id_table[]` maps enumerated symbolic device slots to USB IDs via `DVB_USB_DEV()`.
- `DIB0700_DEFAULT_DEVICE_PROPERTIES`, `DIB0700_DEFAULT_STREAMING_CONFIG(ep)`, and `DIB0700_NUM_FRONTENDS(n)` reduce repeated property setup.
- Board attach functions include `bristol_frontend_attach`, `stk7700p_frontend_attach`, `stk7070p_frontend_attach`, `stk807x_frontend_attach`, `stk809x_frontend_attach`, `nim9090md_frontend_attach`, `s5h1411_frontend_attach`, `lgdt3305_frontend_attach`, and `xbox_one_attach`.
- PID filter shims include `stk7700p_pid_filter`, `stk70x0p_pid_filter`, `stk80xx_pid_filter`, and `dib90x0_pid_filter`.

## Control Flow
The DiB0700 core probes against `dib0700_devices[]`. For a matching device description, the common dvb-usb initialization allocates per-device and per-adapter state, registers I2C, initializes URB streaming, then calls the selected `.frontend_attach` and `.tuner_attach` callbacks. Attach callbacks usually reset board GPIOs, configure clocks or power rails, enumerate one or more demods on I2C, initialize the frontend object, and then attach a tuner on either the main bus or a demod-provided tuner I2C master. Runtime feed control enters the common DVB path, which calls the PID filter and streaming callbacks from the selected property entry.

## Dependencies
The file depends on the DiB0700 core declarations from `dib0700.h` and demod/tuner modules including `dib3000mc`, `dib7000m`, `dib7000p`, `dib8000`, `dib9000`, `mt2060`, `mt2266`, `xc2028`, `xc5000`, `xc4000`, `s5h1411`, `dib0070`, `dib0090`, `lgdt3305`, `mxl5007t`, `mn88472`, and `tda18250`. It also relies on common dvb-usb property structures, USB ID macros, RC maps, and Linux DVB frontend attach conventions.

## Integration Points
The main integration point is the DiB0700 core, which supplies low-level helpers such as `dib0700_set_gpio`, `dib0700_ctrl_clock`, `dib0700_streaming_ctrl`, `dib0700_i2c_algo`, `dib0700_download_firmware`, `dib0700_identify_state`, `dib0700_change_protocol`, and remote-control bulk behavior. The common dvb-usb framework reads the property table to create DVB adapters, demuxes, frontends, tuners, remote devices, and stream URBs. Tuner callbacks use frontend `.callback` hooks for reset commands from xc2028/xc4000/xc5000.

## Risks
Many attach paths encode board-specific GPIO timing and I2C addresses; small changes can break one product while leaving others unaffected. Several paths depend on firmware version behavior, especially remote handling and new I2C API selection. Multi-adapter devices share I2C enumeration and board power sequencing, so adapter order matters. The large static USB ID/property table is order-sensitive because enumerators index into `dib0700_usb_id_table[]`. Firmware names, stream endpoints, and PID filter counts must match the bridge firmware and demod capabilities.

## Test/Build Signals
Build coverage requires the DiB0700 core and the referenced demod/tuner modules or stubs to be enabled. Useful smoke signals are successful module build, USB ID table registration, firmware load of `dvb-usb-dib0700-1.20.fw`, I2C adapter creation, frontend attach logs, tuner attach logs, PID filtering under live feeds, and RC events for both old firmware polling and firmware 1.20 bulk-mode devices. For board-specific changes, test at least one representative single-tuner, dual-tuner, DiB8000, DiB9000, hybrid ATSC, and Xbox One tuner path if hardware is available.
