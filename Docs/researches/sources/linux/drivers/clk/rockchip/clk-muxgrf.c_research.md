# Research: sources/linux/drivers/clk/rockchip/clk-muxgrf.c

## Purpose

This file implements a Rockchip clock mux whose select bits live in a GRF/syscon regmap rather than the usual CRU register block.

## Important APIs/Data Structures

- `struct rockchip_muxgrf_clock` stores the `clk_hw`, regmap, register offset, field shift and width, and mux flags.
- `rockchip_muxgrf_get_parent()` reads the regmap field and returns the selected parent index.
- `rockchip_muxgrf_set_parent()` writes the parent index using either hiword-mask writes or `regmap_update_bits()`.
- `rockchip_clk_register_muxgrf()` is the public constructor.

## Control Flow

- Registration validates the regmap, allocates the wrapper, initializes the CCF mux callbacks, and registers the clock with the provided parent list.
- Parent reads are straightforward: the code reads the register, shifts and masks the value, and returns it as the current mux index.
- Parent changes compute the shifted value plus an appropriate write mask, then update the regmap according to whether `CLK_MUX_HIWORD_MASK` is set.
- Rate selection is delegated to the generic `__clk_mux_determine_rate()` helper.

## Dependencies

- Regmap for syscon-style register access.
- Common clock framework mux APIs.
- Rockchip-local shared definitions from `clk.h`.

## Integration Points

- SoC-specific Rockchip drivers use this helper when a mux belongs to a GRF register block rather than the CRU.
- The helper integrates seamlessly with generic CCF mux rate determination, so only the register-access backend differs from standard mux registration.
- Platforms can choose hiword-mask or read-modify-write semantics through the passed `mux_flags`.

## Risks

- Like the GRF gate helper, this code relies on the caller supplying correct field geometry and flag semantics; errors are easy to compile and hard to diagnose.
- It returns `-EOPNOTSUPP` only when the regmap itself is unavailable. Logical configuration mistakes in width, shift, or parent ordering will instead surface as runtime misselection.
- There is no explicit locking here; serialization is delegated to regmap and the wider syscon usage model.

## Test/Build Signals

- Build signal: this helper depends on regmap and common clock mux support and is linked into the shared Rockchip clock object.
- Registration signal: an error-pointer regmap should cause immediate failure.
- Runtime signal: changing parents through CCF should update the GRF field and be reflected by subsequent `get_parent()` calls.
- Integration signal: rate determination should follow the generic mux helper and therefore respect parent capabilities rather than introducing Rockchip-specific policy.
