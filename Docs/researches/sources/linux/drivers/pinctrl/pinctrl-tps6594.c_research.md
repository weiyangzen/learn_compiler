# Research: sources/linux/drivers/pinctrl/pinctrl-tps6594.c

## Purpose

`pinctrl-tps6594.c` provides pinctrl and GPIO support for TI TPS6594-family PMICs and related TPS6593, LP8764, TPS65224, and TPS652G1 variants. It exposes PMIC GPIO pins as one-pin pinctrl groups, maps variant-specific alternate functions to GPIO configuration register mux fields, and delegates GPIO line operations to `gpio-regmap`.

## Important APIs and Data Structures

- `struct tps6594_pinctrl_function` combines a `struct pinfunction` group list with the mux value to write.
- `struct muxval_remap` handles variant/pin-specific mux value exceptions for pins whose function encodings differ from the common table.
- `struct tps6594_pinctrl` stores the parent PMIC, gpio-regmap handle, pinctrl device, selected function table, selected pin table, mux mask, and remap table.
- Static pin/function group-name tables describe supported pins and alternate functions for TPS6594-like and TPS65224-like devices.
- Template `struct tps6594_pinctrl` instances are copied during probe according to `tps->chip_id`.
- `tps6594_gpio_regmap_xlate()` translates gpio-regmap direction, input, and output bases into PMIC registers and bit masks.
- `tps6594_pmx_ops` and `tps6594_pctrl_ops` expose pinmux and one-pin group operations.

## Control Flow

Probe obtains the parent `struct tps6594` from the MFD parent, allocates a pinctrl descriptor and state, selects the right pin table, function table, GPIO count, GPIOs-per-register value, mux mask, and remap table based on chip ID, then registers pinctrl and gpio-regmap.

Pinctrl groups are one per pin. Generic group DT mapping is used, so function/group references from firmware map onto the static group and function tables.

Function APIs return the selected variant's function count, names, and legal group lists. `tps6594_pmx_set_mux()` gets the function's mux value, applies any group-specific remap entry, and writes the mux selector bits in the target GPIO configuration register.

GPIO direction through pinmux simply sets the pin's mux to the GPIO function. Actual GPIO input/output/direction register accesses are handled by gpio-regmap using `TPS6594_REG_GPIO_IN_1`, `TPS6594_REG_GPIO_OUT_1`, and `TPS6594_REG_GPIOX_CONF(0)`.

`tps6594_pmx_set()` applies the mux value shifted by `TPS6594_OFFSET_GPIO_SEL` and uses a variant mask. TPS65224 GPIO6 has a special mux mask.

## Dependencies

- Parent TPS6594 MFD state and register definitions from `linux/mfd/tps6594.h`.
- Regmap access to PMIC GPIO configuration and data registers.
- `gpio-regmap` for GPIO line operations.
- Pinctrl and generic DT pinconf group mapping helpers, although this driver exposes pinmux rather than custom pinconf.
- Platform device ID `tps6594-pinctrl`.

## Integration Points

- The driver is an MFD child of the PMIC core and switches behavior on `tps->chip_id`.
- Supported families share one platform driver but differ in pin arrays, function arrays, mux masks, and gpio-regmap GPIO counts.
- Pinctrl consumers use function names such as `gpio`, `nsleep1`, `wkup`, `sda_i2c2_sdo_spi`, or variant-specific names like `cs_spi`.
- GPIO consumers interact with the gpio-regmap chip registered from this driver; pinmux ensures a line is placed into GPIO mode.
- Remap tables encode exceptions for TPS6594 GPIO8/GPIO9 and TPS65224 GPIO5 function encodings.

## Risks

- Variant tables must stay synchronized with PMIC register definitions; a wrong group list or mux value can route safety-related PMIC pins incorrectly.
- The default branch in chip selection does not fail immediately, so an unsupported `chip_id` would leave partially initialized descriptor/state before registration attempts.
- Remap table matching depends on group selector numbers corresponding exactly to pin numbers.
- GPIO direction register translation uses `TPS6594_BIT_GPIO_DIR` for each `GPIOX_CONF` register and assumes gpio-regmap direction semantics match the PMIC bit definition.
- The driver has no custom pinconf support, so electrical configuration beyond mux and GPIO data direction must be handled elsewhere if needed.

## Test and Build Signals

- Build signals include MFD TPS6594, regmap, gpio-regmap, pinctrl, and generic group DT mapping APIs.
- Probe tests should cover TPS652G1, TPS65224, TPS6593, TPS6594, and LP8764 chip IDs, including GPIO count and mux mask differences.
- Functional tests should verify every function table entry against allowed groups, remapped mux values for exceptional pins, GPIO mode selection, gpio-regmap input/output/direction access, and rejection or safe behavior for unsupported chip IDs.
- Register-level validation should inspect `GPIOX_CONF` mux selector bits after pinctrl state application.
