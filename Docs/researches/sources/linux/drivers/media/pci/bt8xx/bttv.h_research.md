# Research: sources/linux/drivers/media/pci/bt8xx/bttv.h

## Purpose
Public bttv header for card IDs, stable shared structures, board descriptions, legacy GPIO exports, subdevice bus interfaces, I2C helpers, and IR entry points used by bttv-related modules.

## Important APIs/Data Structures
Defines many `BTTV_BOARD_*` numeric IDs, card-specific GPIO constants, `struct bttv_core`, `struct tvcard`, `struct bttv_sub_device`, and `struct bttv_sub_driver`. Declares external card setup helpers such as `bttv_idcard()`, `bttv_init_card1()`, `bttv_init_card2()`, and `bttv_init_tuner()`. Exposes legacy GPIO APIs, `bttv_gpio_*()` helpers, `bttv_call_all()`/`bttv_call_all_err()`, I2C read/write/EEPROM helpers, and IR init/fini/IRQ functions.

## Control Flow
This header has no executable flow. It defines compile-time board identity constants, macros such as `MUXSEL()` for packing per-input mux settings, and function prototypes that connect the core driver, card database, GPIO, I2C, and input support.

## Dependencies
Includes Linux V4L2, I2C, V4L2 device, and tuner headers. It forward-declares `struct bttv` while exposing `struct bttv_core` and `struct tvcard` to companion modules.

## Integration Points
Included by private bttv code and external bt8xx companion drivers needing card IDs, GPIO access, or subdevice registration. The `bttv_tvcards[]` declaration is the bridge from board database code to the core driver and input/audio/video paths.

## Risks
Because it is a public-ish interface, changes can break companion modules. Board ID constants are ABI-like within this driver family. The `MUXSEL()` preprocessor packing requires literal octal-safe digits from 0 to 3 and is easy to misuse. The shown `struct tvcard` contains a duplicated `audio_mode_gpio` member, which would be a compile-time issue in a normal C definition and should be treated as a source-integrity risk.

## Test/Build Signals
Build signals are broad: all bttv translation units and companion modules must compile with this header. Practical validation includes card table initialization, correct mux selection through `bttv_muxsel()`, successful symbol resolution for exported GPIO/subdevice helpers, and no duplicate-member or prototype mismatch compiler errors.
