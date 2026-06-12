# Research: sources/linux/arch/arm/plat-orion/include/plat/mpp.h

## Purpose
This header defines the public encoding scheme and configuration entry point for Orion multi-purpose pins (MPP). It provides a compact way for mach code to describe per-pin mux selections plus whether each selected function should still be treated as a legal GPIO input or output.

## Important APIs/data structures
- Encoding helpers:
  - `MPP_NUM(x)` extracts the pin number
  - `MPP_SEL(x)` extracts the mux select field
  - `GENERIC_MPP(_num, _sel, _in, _out)` builds an encoded MPP descriptor
- GPIO capability flags embedded into the encoded descriptor:
  - `MPP_INPUT_MASK`
  - `MPP_OUTPUT_MASK`
- Public configuration API:
  - `orion_mpp_conf(unsigned int *mpp_list, unsigned int variant_mask, unsigned int mpp_max, void __iomem *dev_bus);`

## Control flow
- The header suggests a table-driven flow:
  1. mach code constructs a null-terminated `mpp_list` of encoded entries
  2. it supplies a variant mask and the maximum supported MPP index
  3. `orion_mpp_conf` walks the list, validates each pin against the variant, programs the register field, and updates GPIO validity
- The encoding deliberately keeps mux select and GPIO-capability metadata in a single value so one table drives both pinmux and GPIO policy.

## Dependencies
- Depends on kernel MMIO types.
- Tightly coupled to `mpp.c` and indirectly to `orion-gpio.h` because MPP configuration updates GPIO valid-input and valid-output state.

## Integration points
- `mpp.c` is the implementation of the public API here.
- GPIO integration is designed in: the `_in` and `_out` bits in `GENERIC_MPP` directly inform `orion_gpio_set_valid`.
- Variant-specific mach code can extend `GENERIC_MPP` with higher-bit feature masks while preserving the generic extraction helpers here.

## Risks
- The encoded integer format is compact but opaque; wrong bit definitions in variant code would silently program the wrong mux or GPIO permissions.
- `variant_mask` filtering is advisory at runtime, so bad tables may only warn and skip entries rather than failing hard.
- Null-terminated table protocols are easy to misuse if the terminating zero is missing.

## Test/build signals
- Interface-level build confidence comes from successful compilation of MPP tables and `mpp.c`.
- Functional validation should cover:
  - mux register programming for several pins
  - rejection or warning of out-of-range pins
  - correct propagation of input/output permissions into GPIO behavior
