# Research: sources/linux/drivers/pinctrl/spacemit/pinctrl-k1.h

## Purpose

This header defines the compact per-pin metadata contract used by the SpacemiT K1/K3 pinctrl driver.

## Important APIs/Data Structures

`enum spacemit_pin_io_type` classifies pins as none, fixed 1.8 V, fixed 3.3 V, or external-voltage. `PIN_POWER_STATE_1V8` and `PIN_POWER_STATE_3V3` provide DT-compatible voltage values. `K1_PIN_IO_TYPE`, `K1_PIN_CAP_IO_TYPE`, and `K1_PIN_GET_IO_TYPE` encode/decode IO type bits in per-pin flags. `K1_FUNC_PIN` initializes entries with pin ID, GPIO mux function, and IO type flags.

## Control Flow

The header has no runtime code beyond inline macro expansion. At runtime, `pinctrl-k1.c` decodes flags with `K1_PIN_GET_IO_TYPE` to decide whether power-source validation and voltage-dependent drive-strength conversion are required.

## Dependencies

It depends on Linux bit and bitfield helpers plus basic device, mutex, spinlock, platform, pinctrl, and pinconf declarations used by the implementation.

## Integration Points

`pinctrl-k1.c` includes this header for constants and initializers used by both K1 and K3 pin data arrays. Device-tree `power-source` values must match the voltage constants here.

## Risks

Only bits 2:1 are currently reserved for IO type; future flags must avoid collisions. The `K1_FUNC_PIN` macro name is K1-specific but is used for K3 data too, which is practical but can obscure that it is a common initializer. Incorrect IO type flags affect external-voltage validation and drive-strength programming.

## Test/Build Signals

Build signals include successful macro use across K1/K3 data arrays. Runtime signals are indirect: debug output should show expected IO type strings and external IO groups should require valid 1800/3300 power-source values.
