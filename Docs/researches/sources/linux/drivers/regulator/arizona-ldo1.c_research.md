# Research: sources/linux/drivers/regulator/arizona-ldo1.c

## Purpose

`arizona-ldo1.c` registers the LDO1 DCVDD supply for Wolfson/Cirrus Arizona and Madera audio devices. It handles device-specific voltage ranges, optional high-current mode, default self-supply constraints, optional enable GPIOs, and parent-device flags that indicate whether DCVDD is internally supplied.

## Important APIs and Data Structures

- `struct arizona_ldo1` stores the regulator device, regmap, default consumer supply/init data, and optional enable GPIO.
- `arizona_ldo1_hc` is the high-current descriptor with 900 mV to 1.2 V settings plus a special 1.8 V high-power selector.
- `arizona_ldo1` and `madera_ldo1` are standard descriptors for Arizona and Madera register maps.
- Default init-data structures encode per-device constraints such as status-only control, DVFS voltage changes, and fixed 1.2 V Madera behavior.
- `arizona_ldo1_common_init()` centralizes OF/platform-data parsing, GPIO acquisition, registration, and external-DCVDD detection.

## Control Flow

Arizona probe allocates state, uses the parent `struct arizona` regmap, selects a descriptor and default constraints based on chip type, and calls common init. Madera probe does the same with `struct madera` and updates `madera->internal_dcvdd`.

OF parsing looks for a child node named `ldo1` and a `DCVDD-supply` phandle. If the phandle points elsewhere or there are no consumers, the driver marks DCVDD as external. Common init builds a consumer supply named `DCVDD`, obtains an optional nonexclusive `wlf,ldoena` GPIO from the parent device, chooses platform/OF/default init data, registers the regulator, and stores driver data.

High-current voltage set/get uses `ARIZONA_LDO1_HI_PWR` in `ARIZONA_LDO1_CONTROL_2` to represent the last selector and otherwise delegates to regmap voltage helpers.

## Dependencies

- Parent Arizona or Madera MFD driver state and regmap.
- Arizona/Madera register definitions and platform data headers.
- Optional OF child node `ldo1`, `DCVDD-supply` phandle, and `wlf,ldoena` GPIO.
- Regulator framework, GPIO consumer API, and platform-driver registration.

## Integration Points

- Registers platform drivers `arizona-ldo1` and `madera-ldo1` synchronously.
- Sets `arizona->external_dcvdd` or `madera->internal_dcvdd` to inform the parent/audio stack of supply topology.
- Supplies the parent codec's `DCVDD` consumer by default.

## Risks

- The enable GPIO is acquired manually from the parent instead of devm-managed against the child, so remove must release it correctly.
- The code assumes high output means regulator off for the enable GPIO.
- External-DCVDD detection depends on OF phandle layout and consumer count; unusual board descriptions can be misclassified.
- The source contains a duplicated assignment of `ldo1->supply.dev_name`, harmless but a maintenance smell.
- High-current mode stores 1.8 V through a separate control bit, so consumers must use the descriptor range rather than assuming all selectors are in the VSEL register.

## Test and Build Signals

- Built as Arizona/Madera LDO1 platform drivers with module aliases `platform:arizona-ldo1` and `platform:madera-ldo1`.
- Runtime checks should cover each chip-type descriptor choice, OF and platform-data init paths, `DCVDD-supply` internal/external cases, optional GPIO behavior, high-current selector handling, and removal cleanup.
