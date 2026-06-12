# Research: sources/linux/include/dt-bindings/pinctrl/pinctrl-cv1800b.h

## Purpose

This generated binding header lists the Sophgo CV1800B pin identifiers used in device-tree pinctrl properties. It names package pins for SD, audio, UART, SPI NOR, I2C, power sequencing, Ethernet, USB, MIPI RX, ADC, and related board functions.

## Important APIs/Data Structures

- `PIN_<name>` macros map each exposed CV1800B pin name to a numeric pin identifier.
- The header includes `<dt-bindings/pinctrl/pinctrl-cv18xx.h>`, making shared `PINMUX()` and `PINMUX2()` helper macros available to consumers.
- The pin numbering is sparse, reflecting vendor pinout definitions rather than a compact local enumeration.
- `_DT_BINDINGS_PINCTRL_CV1800B_H` protects the declarations.

## Control Flow

There is no control flow. DTS preprocessing substitutes pin IDs and shared `PINMUX` encodings into device-tree pinctrl arrays. The CV18xx pinctrl driver later decodes the packed values.

## Dependencies

- Directly depends on `pinctrl-cv18xx.h` for mux packing helpers and the invalid secondary mux sentinel.
- Semantically depends on the CV1800B pinctrl driver and vendor-derived pinout numbering.
- Consumed by CV1800B device trees.

## Integration Points

- Integrates with CV1800B board pinctrl nodes that use `PINMUX(PIN_..., mux)` or `PINMUX2(PIN_..., mux, mux2)` style values.
- Shares the CV18xx helper ABI with related Sophgo CV/SG parts.
- The named pins line up with major board interfaces such as SD0/SD1, SPI NOR boot, Ethernet PHY pins, and MIPI camera lanes.

## Risks

- Sparse numeric IDs make accidental renumbering hard to detect by visual inspection.
- The file is generated from vendor data; manual edits can diverge from the source pinout.
- Missing pins may represent unsupported/unbonded pads, so adding names without driver support can create invalid DTBs.
- Any change to pin IDs breaks existing DTS expectations.

## Test/Build Signals

- CV1800B DTB builds catch missing pin names and include failures.
- `dtbs_check` can catch binding shape errors but may not validate each vendor pin number.
- Hardware validation should confirm boot media, SD, Ethernet, UART, I2C, USB detect, and MIPI/audio pins configured through this header.
