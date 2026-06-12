# Research: sources/linux/drivers/clk/qcom/clk-krait.h

## Purpose
- Declares Krait-specific clock descriptor structures for muxes and small dividers.
- Defines the static contract used by Krait CPU/L2 clock drivers and the implementation in `clk-krait.c`.

## Important APIs/Data Structures
- `struct krait_mux_clk` stores parent-map encoding, register offset, bit mask/shift, low-power mirror option, safe selection, reparent bookkeeping, and an optional erratum flag.
- `struct krait_div2_clk` stores offset, width, shift, and low-power mirroring for the simple divider clock.
- `to_krait_mux_clk()` and `to_krait_div2_clk()` provide cast helpers.
- `krait_mux_clk_ops` and `krait_div2_clk_ops` are the exported CCF ops declarations.

## Control Flow
- Platform drivers instantiate these descriptors, assign the declared ops in their `clk_init_data`, and let `clk-krait.c` drive the hardware-specific sequencing.
- The notifier field in `krait_mux_clk` allows owners to attach rate-change or parent-change coordination around the mux primitive.

## Dependencies
- Depends on `<linux/clk-provider.h>` because these structs embed `clk_hw`.
- Requires the implementation in `clk-krait.c` and external Krait register accessor support.

## Integration Points
- Used by Krait CPU clock drivers to describe both active and low-power mirrored selections.
- The parent-map and erratum fields directly feed the switching logic in the implementation.

## Risks
- The structs are tightly coupled to the indirect-register layout; misuse is easy to compile and hard to detect before runtime.
- State fields like `safe_sel`, `old_index`, and `reparent` imply higher-level driver coordination that is not enforced here.

## Test/Build Signals
- Build-time validation is limited to struct/ops consistency with `clk-krait.c`.
- Runtime confidence comes from correct parent decoding and stable CPU/L2 switching on Krait hardware.
