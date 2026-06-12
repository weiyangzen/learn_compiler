# Research: sources/linux/drivers/media/usb/cx231xx/cx231xx-pcb-cfg.c

## Purpose

`cx231xx-pcb-cfg.c` defines static PCB scenario descriptions for cx231xx hardware layouts and implements `initialize_cx231xx()`, which reads the board configuration register and selects the active scenario. The selected scenario tells the rest of the driver which USB interfaces and source modes exist for self-powered or bus-powered devices.

## Important APIs and Data Structures

- `cx231xx_Scenario[]` is a static array of `struct pcb_config` records. Each record describes power type, USB speed, supported modes, TS/analog source capabilities, per-mode indexes, configuration count, and high-speed/full-speed interface mappings.
- `initialize_cx231xx(struct cx231xx *dev)` is the only function in this file. It reads `BOARD_CFG_STAT`, decodes power/source bits, copies the selected `struct pcb_config` into `dev->current_pcb_config`, and sets `dev->current_scenario_idx`.
- Module parameter `pcb_debug` enables logging of decoded scenario state.

## Control Flow

`initialize_cx231xx()` initializes default TS sources, reads four bytes from `BOARD_CFG_STAT` with `cx231xx_read_ctrl_reg()`, converts the result from little-endian, and extracts the USB speed bit. If the board is bus-powered, it masks with `BUSPOWER_MASK` and selects digital-only, analog-only, or DIF-only scenarios. If self-powered, it masks with `SELFPOWER_MASK` and selects digital-only, dual digital, analog-only, dual, triple, or compressor scenarios.

For scenarios whose sources depend on register-derived state, the function updates `speed`, `ts1_source`, `ts2_source`, or `analog_source` fields in the static scenario entry before copying it to the device. Unknown bus-powered configurations return `1`, while unknown self-powered configurations return `-ENODEV`.

## Dependencies

The file includes `cx231xx.h` and `cx231xx-conf-reg.h`. It depends on constants and structures declared in `cx231xx-pcb-cfg.h`, register IDs such as `BOARD_CFG_STAT`, USB vendor register access through `cx231xx_read_ctrl_reg()`, and Linux module parameter/logging support.

## Integration Points

- `cx231xx-core.c` uses `dev->current_pcb_config.hs_config_info[0].interface_info` to translate logical interface indexes such as TS1, video, VANC, HANC, and audio into USB interface numbers.
- Board initialization outside this subset must call `initialize_cx231xx()` before alternate setting selection or endpoint setup uses `dev->current_pcb_config`.
- DVB availability and analog/DIF source handling rely on the selected scenario's `mode`, `ts1_source`, `ts2_source`, and `analog_source`.
- The header constants `MOD_*` and `SOURCE_*` connect this scenario data to later mode and source decisions.

## Risks

- The function mutates entries in the global `cx231xx_Scenario[]` table before copying them. Multiple devices with different runtime configuration could temporarily share modified static state during initialization.
- The bus-powered invalid-config path returns positive `1` instead of a negative errno, so callers must treat any nonzero value as failure.
- The table in this file only defines a subset of the enum scenarios declared in the header. Unsupported indexes exist as constants but have no static record here.
- Many interface indexes use `NOT_SUPPORTED`; downstream code must avoid blindly adding one to unsupported indexes and calling `usb_set_interface()`.
- `analog_source` is initialized to zero, then copied into some analog scenarios even though header constants define explicit source bits. Consumers must interpret zero according to the driver convention for those scenarios.

## Test and Build Signals

- Build signal is successful compilation with the cx231xx register and PCB headers.
- Runtime debug with `pcb_debug=1` should show `SC(0x00) register`, selected scenario, power type, mode, speed, TS sources, and analog source.
- Hardware validation should cover bus-powered digital, bus-powered analog, bus-powered DIF, self-powered digital, self-powered dual/triple, and compressor configurations where hardware is available.
- Negative tests should inject or observe unsupported `BOARD_CFG_STAT` combinations and confirm probe failure is handled without later alternate-setting use of invalid PCB data.
