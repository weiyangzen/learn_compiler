# Research: sources/linux/include/dt-bindings/pinctrl/pinctrl-cv18xx.h

## Purpose

This shared Sophgo CV18xx-family binding header defines the packed pinmux encoding helpers used by multiple CV/SG device-tree pinctrl headers. It centralizes how a pin ID, primary mux value, and optional secondary mux value are represented in a single integer cell.

## Important APIs/Data Structures

- `PIN_MUX_INVALD` is the sentinel value `0xff` used when no secondary mux is present. The macro name contains the spelling `INVALD` as part of the public binding API.
- `PINMUX2(pin, mux, mux2)` packs a 16-bit pin ID, an 8-bit primary mux, and an 8-bit secondary mux into a 32-bit value.
- `PINMUX(pin, mux)` calls `PINMUX2(pin, mux, PIN_MUX_INVALD)` for the common two-field case.
- `_DT_BINDINGS_PINCTRL_CV18XX_H` is the include guard.

## Control Flow

The header has no runtime control flow. It performs C-preprocessor arithmetic during DTS compilation. The packed values become device-tree cells decoded by the Sophgo pinctrl driver.

## Dependencies

- No direct include dependencies.
- Downstream SoC-specific headers depend on it for `PINMUX()`/`PINMUX2()`.
- Semantically depends on the CV18xx-family driver decoding bits 0-15 as pin, bits 16-23 as primary mux, and bits 24-31 as secondary mux.

## Integration Points

- Included by `pinctrl-cv1800b.h`, `pinctrl-cv1812h.h`, `pinctrl-sg2000.h`, and `pinctrl-sg2002.h`.
- Provides a consistent DT ABI for single-stage and two-stage mux selections across related Sophgo SoCs.
- Board DTS files combine SoC-specific `PIN_*` constants with these packing helpers.

## Risks

- The misspelled sentinel name is ABI-visible; correcting the spelling without compatibility would break DTS sources.
- Bit-width truncation is intentional, so pin IDs or mux values outside the encoded ranges are silently masked.
- A mismatch between helper packing and driver decoding would affect every dependent SoC header.
- SG2042 uses a different local `PINMUX` encoding and should not be assumed compatible with this header.

## Test/Build Signals

- DTS compilation validates macro availability and arithmetic syntax.
- Build coverage of dependent CV/SG device trees confirms include paths and basic usage.
- Driver-level tests or hardware pinctrl inspection are needed to confirm decoded primary and secondary mux fields.
