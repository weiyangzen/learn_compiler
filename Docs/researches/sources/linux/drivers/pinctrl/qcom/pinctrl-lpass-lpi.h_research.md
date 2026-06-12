# Research: sources/linux/drivers/pinctrl/qcom/pinctrl-lpass-lpi.h

## Purpose

This header defines the shared LPASS LPI pinctrl register constants, helper macros, variant data structures, flags, and exported probe/remove prototypes used by Qualcomm LPASS low-power island pinctrl drivers. It is the contract between the generic implementation in `pinctrl-lpass-lpi.c` and SoC-specific LPASS LPI table files.

## Important APIs/Data Structures

- Register constants describe LPASS LPI TLMM layout: `LPI_GPIO_CFG_REG`, `LPI_GPIO_VALUE_REG`, `LPI_TLMM_REG_OFFSET`, optional `LPI_SLEW_RATE_CTL_REG`, and masks for pull, function, drive strength, output enable, input value, and output value.
- Bias constants encode the hardware pull states: disable, pull-down, keeper, and pull-up.
- `LPI_GPIO_DS_TO_VAL(v)` converts generic drive-strength milliamp values to the hardware encoding.
- `LPI_FUNCTION(fname)` creates a `struct lpi_function` initializer from a function enum and its `fname##_groups` list.
- `LPI_PINGROUP()` and `LPI_PINGROUP_OFFSET()` create `struct lpi_pingroup` initializers with function slots for GPIO plus four alternate functions, optional slew offset, and optional predefined register offset.
- `LPI_FLAG_SLEW_RATE_SAME_REG` tells the implementation that slew bits live in the same per-pin config register.
- `LPI_FLAG_USE_PREDEFINED_PIN_OFFSET` tells the implementation to use each group's `pin_offset` rather than `LPI_TLMM_REG_OFFSET * pin`.
- `struct lpi_pingroup`, `struct lpi_function`, and `struct lpi_pinctrl_variant_data` define the variant table ABI.
- `lpi_pinctrl_probe()` and `lpi_pinctrl_remove()` are the exported lifecycle entry points for variant platform drivers.

## Control Flow

This header has no executable control flow. Its macros expand at compile time in SoC-specific LPASS LPI drivers to create tables consumed by `pinctrl-lpass-lpi.c`. At runtime, variant drivers pass a `struct lpi_pinctrl_variant_data` pointer through OF match data; the implementation uses the register constants, group arrays, function arrays, and flags from this header to calculate MMIO offsets and program mux/pinconf state.

## Dependencies

The header includes `linux/array_size.h`, `linux/bits.h`, and `../core.h`, and forward-declares `platform_device` and `pinctrl_pin_desc`. It depends on function enum naming conventions such as `LPI_MUX_gpio` and `LPI_MUX_<fname>` being defined by each variant source before the macros are used. It is tightly coupled to the implementation file's expectations about group indexes, pin offsets, and flag semantics.

## Integration Points

SoC-specific LPASS LPI pinctrl drivers include this header to build their `pins`, `groups`, and `functions` arrays and to call the shared probe/remove helpers. The generic implementation includes it for register definitions and data-structure definitions. Device-tree integration is indirect: compatible-specific OF match entries in variant files carry `struct lpi_pinctrl_variant_data`, while pinctrl state strings must match the function and group names generated with these macros.

## Risks

Macro-generated tables can hide type and ordering mistakes. `LPI_PINGROUP()` always emits five function slots, so variants with fewer or more hardware mux choices need careful placeholder handling or a different macro. `LPI_GPIO_DS_TO_VAL(v)` performs arithmetic without validation; invalid drive strengths can produce unexpected encodings if callers do not constrain them. The two flags materially change register addressing, so variant authors must choose them based on hardware documentation. `LPI_NO_SLEW` is a sentinel in a signed field and must not be confused with a valid bit offset.

## Test/Build Signals

Build-time checks should compile at least one variant using `LPI_FUNCTION`, `LPI_PINGROUP`, and `LPI_PINGROUP_OFFSET`, ensuring enum names and group arrays line up. Runtime validation belongs mostly to `pinctrl-lpass-lpi.c`: probe with variant data, mux selection, pinconf operations, slew writes in both same-register and separate-register modes, and predefined-offset variants. Header-only changes should be checked for ABI compatibility with all LPASS LPI variant sources.
