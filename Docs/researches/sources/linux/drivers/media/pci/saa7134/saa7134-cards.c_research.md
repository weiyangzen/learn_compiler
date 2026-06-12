# Research: sources/linux/drivers/media/pci/saa7134/saa7134-cards.c

## Purpose

This file is the board-identification and board-configuration database for Philips/NXP SAA713x PCI media capture cards. It maps PCI subsystem IDs to SAA7134 board IDs, describes each supported board's inputs, audio routing, tuner/radio configuration, GPIO masks, MPEG/DVB transport capabilities, and board-specific quirks, then performs early and late board initialization.

The file is mostly static metadata, but it also contains the callback and initialization logic needed to reset tuners, toggle AGC paths, read EEPROM-derived board variants, set up analog mode on hybrid boards, instantiate tuner subdevices, and register tuner private configuration.

## Important APIs/Data Structures

`saa7134_input_name[]` maps `enum saa7134_input_types` values to user-facing input names such as `"Television"`, `"Composite"`, `"S-Video"`, and `"Radio"`.

`saa7134_boards[]` is the central `struct saa7134_board` table. Each indexed entry is keyed by an `SAA7134_BOARD_*` numeric ID from `saa7134.h` and can define:

- `name` and `audio_clock`.
- `gpiomask`.
- `inputs[]`, `radio`, and `mute` entries containing input type, video mux (`vmux`), audio mux (`amux`), and GPIO value.
- `tuner_type`, `radio_type`, `tuner_addr`, `radio_addr`, `empress_addr`, and `rds_addr`.
- `tda9887_conf` and `tda829x_conf`.
- `video_out`, `mpeg`, `ts_type`, `vid_port_opts`, and `ts_force_val`.

`saa7134_bcount` exports the number of board entries using `ARRAY_SIZE(saa7134_boards)`.

`saa7134_pci_tbl[]` maps Philips SAA7130/SAA7133/SAA7134/SAA7135 PCI device IDs plus subvendor/subdevice pairs to `driver_data` board IDs. `MODULE_DEVICE_TABLE(pci, saa7134_pci_tbl)` exposes this table for module autoloading.

`aver_a706_std_map` is a small board-specific `tda18271_std_map` used by the AVerMedia A706 board configuration.

Tuner callback helpers include `saa7134_xc2028_callback()`, `saa7134_xc5000_callback()`, `saa7134_tda8290_827x_callback()`, `saa7134_tda8290_18271_callback()`, and AGC helpers for TDA18271-based boards.

`saa7134_board_init1()` is early board setup, mainly GPIO, reset, power, and remote-control flags.

`saa7134_board_init2()` is late setup after I2C is working. It handles EEPROM/I2C-based board fixups, hybrid-board analog initialization, tuner subdevice creation, tuner setup, and select FM tuner private configuration.

## Control Flow

PCI probing in the core driver uses `saa7134_pci_tbl[]` to choose an initial board ID. Core setup then copies board properties from `saa7134_boards[dev->board]` into the device and calls `saa7134_board_init1()` before later I2C-dependent initialization calls `saa7134_board_init2()`.

`saa7134_board_init1()` first clears GPIO output mode, reads the current GPIO status into `dev->gpio_value`, and logs it because many boards encode tuner or option state in GPIO pins. It then switches on `dev->board` to apply board-specific handling. Common actions include marking `dev->has_remote` as GPIO or I2C based, warning about cards with ambiguous tuner populations, powering tuner chips up or down through GPIO, resetting tuner/demodulator chips with GPIO pulses and sleeps, enabling fans, disabling problematic remote chips, clearing a production test register, and selecting initial analog/digital GPIO states.

`saa7134_tuner_callback()` is exported for tuner and DVB frontend users. It dispatches by `dev->tuner_type`: TDA8290 callbacks handle either TDA827x or TDA18271 companion chips, XC2028 callbacks reset tuner GPIOs, and XC5000 callbacks reset or initialize tuner-related hardware. Unsupported tuner types or missing device private data return `-EINVAL`.

The TDA18271 AGC path is board-specific. Hauppauge HVR11x0, KWorld SBTVD, KWorld PC150U, and Leadtek HDTV200H boards each use different GPIO lines and timing to switch analog versus digital AGC mode.

`hauppauge_eeprom()` parses Hauppauge analog EEPROM data with `tveeprom_hauppauge_analog()`, warns for unknown model numbers, and logs the detected model.

`saa7134_board_init2()` handles operations that require I2C. Its switch can:

- Probe BMK MPEX tuner presence and rewrite `dev->board` between tuner/no-tuner variants.
- Read MD7134 EEPROM structures to determine tuner type and manually switch hybrid tuners into analog mode.
- Reconfigure autodetected Philips EUROPA/TIGER and Compro VideoMate variants based on EEPROM bytes.
- Put hybrid boards into analog mode by writing to channel decoder devices at I2C addresses such as `0x08`, `0x09`, `0x0a`, or `0x0b`.
- Wake or probe I2C remote-controller chips.
- Enable tuner IF paths that boot disabled.
- Initialize KWorld SBTVD GPIO state.

After board-specific late setup, `saa7134_board_init2()` instantiates tuner subdevices when not resuming and when the board has a tuner. It may instantiate a radio tuner at an explicit address, a demodulator when `TDA9887_PRESENT` is set, and a TV tuner either by probing standard address lists or using `dev->tuner_addr`. It then calls `saa7134_tuner_setup()`.

`saa7134_tuner_setup()` sends `TUNER_SET_TYPE_ADDR` style configuration through `saa_call_all(dev, tuner, s_type_addr, ...)`. It configures radio and TV tuner modes separately, passes the board's `tda829x_conf`, applies TDA9887 private config when present, and configures XC2028 firmware/demodulator options when the selected tuner type is `TUNER_XC2028`.

Finally, `saa7134_board_init2()` applies additional private tuner config for TEA5767 FM tuners on selected boards.

## Dependencies

The file depends on SAA7134 core definitions from `saa7134.h` and register addresses/macros from `saa7134-reg.h`. It uses the board ID macros, input/audio enums, `struct saa7134_board`, `struct saa7134_input`, `struct saa7134_dev`, register access helpers, GPIO helpers, and `saa_call_all()`.

Linux subsystem dependencies include PCI device ID matching, I2C adapter/client/message APIs, sleeps, logging, and module device-table generation.

Media subsystem dependencies include V4L2 common helpers, tuner subdevice setup, tuner address lists, private tuner configuration, Hauppauge TV EEPROM parsing, and tuner-specific headers for XC2028, XC5000, TEA5767, TDA18271, TDA8290, and S5H1411-related configurations.

The board table feeds other SAA7134 files. Video input enumeration, audio routing, MPEG/DVB transport setup, IR setup, TV audio clock configuration, RDS/Empress subdevice creation, and ALSA naming all read `saa7134_boards[]` or `saa7134_input_name[]`.

## Integration Points

`saa7134_pci_tbl[]` is consumed by the SAA7134 PCI driver as its `id_table`; the `driver_data` board ID is the first bridge from hardware identity to board configuration.

`saa7134_boards[]` is exported and used throughout the driver. The core probe path reads tuner/radio/tda9887 defaults, video code enumerates inputs and names, TV audio code uses audio clocks and input names, TS/DVB/Empress paths inspect MPEG and transport settings, input/IR code uses board names and remote flags, and the ALSA module uses board names in load diagnostics.

`saa7134_board_init1()` integrates with the core before full I2C setup and before input initialization. It sets GPIO and remote-control state that later subsystems rely on.

`saa7134_board_init2()` integrates after I2C is available. It creates V4L2 tuner subdevices, configures tuner private data, and may rewrite `dev->board`, `dev->tuner_type`, `dev->tda9887_conf`, or `dev->has_remote` based on EEPROM or probing.

`saa7134_tuner_callback()` is exported for tuner modules and DVB frontends that need card-specific reset or mode switching while sharing the SAA7134 device private pointer.

The static board descriptors are also an integration contract with userspace: board names, input ordering, radio presence, and subsystem ID matching determine how V4L2 devices appear and what users can select.

## Risks

The board table is very large and index-based. A wrong `SAA7134_BOARD_*` index, duplicated subsystem ID, or misplaced descriptor can bind real hardware to the wrong GPIO, tuner, or input routing configuration.

Many PCI subsystem IDs map to multiple revisions or OEM variants. Several late fixups rely on EEPROM bytes or I2C probes to disambiguate. Incorrect autodetection can leave the tuner absent, select the wrong tuner type, or expose unsupported inputs.

GPIO writes are board-specific and often control reset, power, antenna, AGC, fan, or remote hardware. A regression in masks, values, ordering, or sleep timing can break only one board family and may be hard to reproduce without hardware.

Some I2C writes ignore return values, while others only log warnings. Hybrid-board analog initialization can fail partially, leaving later tuner setup to run against hardware that was not switched into the expected mode.

`saa7134_board_init2()` can change `dev->board` after earlier initialization. Any subsystem that cached board-derived values before this point must be updated explicitly; the file handles several tuner fields, but this remains a risk when adding new board-derived state.

Remote-control setup is split between early and late paths. The ASUSTeK TVFM7135/P7131 analog fixup explicitly calls `saa7134_input_init1()` to catch up, showing that board rewrites after IR/input initialization need special care.

The exported tuner callback dispatches primarily by `dev->tuner_type`, then by board in helper functions. Adding a new board with an existing tuner may still require callback updates if its reset or AGC wiring differs.

Because the table includes MPEG/DVB transport and analog V4L2 configuration, a change intended for analog capture can affect digital frontend attachment or transport-stream capture.

## Test/Build Signals

Build coverage should catch broken initializers, missing board IDs, missing tuner constants, and mismatches with `struct saa7134_board` fields. Warnings are especially useful because the table uses many designated initializers and board-specific conditional paths.

PCI module alias generation should include entries from `MODULE_DEVICE_TABLE(pci, saa7134_pci_tbl)`, and the core driver's PCI table should still reference `saa7134_pci_tbl`.

Probe-time logs are important runtime signals: board init should log the initial GPIO value, ambiguous FlyVideo/MD5044 warnings should appear only for affected boards, Hauppauge EEPROM models should be logged for HVR boards, and board reconfiguration messages should appear when EEPROM fixups change `dev->board`.

Analog smoke tests should verify that each exposed input name, video mux, audio mux, radio input, mute input, and audio clock matches the target board descriptor.

Hybrid-board tests should verify that `saa7134_board_init2()` switches hardware into analog mode before tuner attachment, instantiates the expected tuner subdevices, and that DVB/frontend callbacks can still reset or switch AGC mode through `saa7134_tuner_callback()`.

Regression tests for table edits should include subsystem-ID lookup, board count consistency through `saa7134_bcount`, and at least a compile check of dependent SAA7134 modules that consume `saa7134_boards[]`, `saa7134_input_name[]`, and `saa7134_tuner_callback()`.
