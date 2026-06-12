# Research: sources/linux/arch/arm/boot/dts/nxp/imx/imx1-pinfunc.h

## Purpose
This header defines i.MX1 pad-mux constants for device-tree source consumers. It provides the symbolic pin/function pairs needed to describe how each configurable pad should be used, covering primary functions, alternate functions, and GPIO mappings for the SoC's multiplexed pins.

## Important APIs/Data Structures
The core data model is documented in the file header: each macro expands to a two-value tuple `<pin mux_id>`. The `mux_id` itself is a packed encoding of:
- `function`
- `direction << 2`
- `gpio_oconf << 4`
- `gpio_iconfa << 8`
- `gpio_iconfb << 10`

The file also documents the pin namespace: `pin` ranges from `0x00` to `0xbf`, representing four ports with 32 configurable pins each. The public API surface is the macro set itself, for example:
- `MX1_PAD_A24__A24`
- `MX1_PAD_A24__GPIO1_0`
- `MX1_PAD_A24__SPI2_CLK`

These macros are the stable symbolic interface board DTS code would reference instead of hard-coding numeric mux values.

## Control Flow
There is no executable control flow in the C sense. The effective control flow is data-driven:
1. A DTS source includes this header.
2. A pinctrl-style property selects one of the `MX1_PAD_*__*` macros per pad usage.
3. The C preprocessor expands the symbolic names into the encoded two-cell tuples.
4. Device-tree compilation preserves those numeric tuples for later interpretation by the i.MX1 pinctrl logic at boot.

The organization of the file mirrors the hardware namespace: a single pad appears in multiple macro definitions, one per legal function.

## Dependencies
This header depends on DTS preprocessing and on a consumer that understands the i.MX1 two-cell encoding format documented in the comment block. It has no local includes beyond the include guard, so its practical dependency is the surrounding device-tree and pinctrl machinery that interprets the emitted tuples.

## Integration Points
The header sits directly in the i.MX DTS directory and is designed to be included by i.MX1 board DTS files. It integrates:
- board-level pad selection
- GPIO fallback selection
- alternate peripheral routing for blocks such as SPI, SSI, UART, LCD, camera, SD, and USB-related pins visible in the macro names

It also aligns with the `CONFIG_SOC_IMX1` build entries in the nearby DTS Makefile, which determine whether i.MX1 DTBs that rely on these definitions are built.

## Risks
The largest risk is misuse of the packed `mux_id` semantics. Because direction and GPIO input/output behavior are folded into one number, a copied macro can look correct by name while encoding the wrong electrical behavior. Another risk is that this older scheme is less self-describing than the newer five-field register tuple used by later i.MX families, which increases the chance of accidental manual value misuse if symbolic macros are bypassed.

## Test/Build Signals
This header provides no self-test logic. Its primary signals are:
- successful preprocessing when included by DTS files
- successful DT compilation when the expanded tuples are syntactically valid
- runtime correctness only if the chosen macros match the intended peripheral routing and GPIO direction behavior

For this file specifically, build success proves the symbols exist; it does not prove the encoded mux behavior is electrically correct on hardware.
