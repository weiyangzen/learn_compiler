# Research: sources/linux/drivers/clk/ingenic/cgu.h

## Purpose
This header defines the declarative model that all Ingenic CGU drivers use. Instead of open-coded per-clock logic, SoC files populate arrays of `struct ingenic_cgu_clk_info`, and the shared engine in `cgu.c` interprets those descriptors to build PLLs, muxes, dividers, gates, fixed dividers, or custom clocks.

## Important APIs and data structures
- Descriptor structs: `ingenic_cgu_pll_info`, `ingenic_cgu_mux_info`, `ingenic_cgu_div_info`, `ingenic_cgu_fixdiv_info`, `ingenic_cgu_gate_info`, and `ingenic_cgu_custom_info`.
- `struct ingenic_cgu_clk_info` is the core schema: name, type bitmask, flags, parent indices, and a union of the per-feature descriptors.
- Runtime structs: `struct ingenic_cgu` holds the mapped register base, DT node, output clock array, and spinlock; `struct ingenic_clk` wraps `clk_hw` plus a backpointer and table index.
- Public constructor APIs: `ingenic_cgu_new()` and `ingenic_cgu_register_clocks()`.

## Control flow
- At compile time, SoC files fill descriptor tables with parent indices and register-field metadata.
- At runtime, `cgu.c` consumes those tables using the types and offsets defined here.
- The `to_ingenic_clk()` macro lets generic ops recover the descriptor index from a `clk_hw`.

## Dependencies
- Linux common clock and OF headers.
- Bit helpers and spinlocks.
- Implementation logic in `ingenic/cgu.c`.

## Integration points
- Included by every Ingenic CGU implementation file in this work item.
- Encodes conventions for how SoC-specific files express bypass bits, busy bits, divider tables, sparse mux parents, and custom clock hooks.

## Risks
- The descriptor language is compact but dense; incorrect bit positions or parent indices can compile successfully and fail only at runtime.
- Some fields have overloaded meanings, such as `bypass_mask` on dividers or `clear_to_gate` on gates, so misunderstandings can invert hardware semantics.
- Because parent references are table indices rather than names, refactoring table layout is error-prone.

## Test/build signals
- Build signal is broad: all Ingenic CGU source files depend on these type definitions.
- Runtime signal is indirect and comes from correct behavior in `cgu.c`, especially for rate calculations, enable state, and mux selection.
- The header has no standalone tests; the correctness burden is on SoC table users and the generic engine.
