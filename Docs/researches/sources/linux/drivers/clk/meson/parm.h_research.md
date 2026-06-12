# Research: sources/linux/drivers/clk/meson/parm.h

## Purpose
This header provides small bitfield helper macros and inline regmap accessors used throughout Meson clock code to describe and manipulate register parameters in a compact, declarative form.

## Important APIs/data structures
- Bitmask macros:
  - `PMASK(width)`
  - `SETPMASK(width, shift)`
  - `CLRPMASK(width, shift)`
- Bitfield helpers:
  - `PARM_GET(width, shift, reg)`
  - `PARM_SET(width, shift, reg, val)`
  - `MESON_PARM_APPLICABLE(p)`
- `struct parm`: compact register field descriptor with `reg_off`, `shift`, and `width`.
- Inline helpers:
  - `meson_parm_read(struct regmap *map, struct parm *p)`
  - `meson_parm_write(struct regmap *map, struct parm *p, unsigned int val)`

## Control flow
1. Callers define a `struct parm` for a register field.
2. `meson_parm_read()` performs `regmap_read()`, then extracts the field with `PARM_GET`.
3. `meson_parm_write()` performs `regmap_update_bits()` using the shifted width mask and value.
4. `MESON_PARM_APPLICABLE()` lets callers skip optional fields whose `width` is zero.

## Dependencies
- Kernel headers: `linux/bits.h` for `GENMASK`, `linux/regmap.h` for register access.

## Integration points
- Commonly used by Meson clock helper implementations such as PLL, MPLL, and divider code to avoid open-coded bit extraction.
- Encodes the implicit convention that a zero-width `struct parm` means “field not present on this SoC/register layout”.

## Risks
- `meson_parm_read()` ignores the return code from `regmap_read()`, so read failures yield whatever value remains in the local variable path after the call contract.
- Macros do not mask `val` before shifting in `PARM_SET`; callers are expected to pass already-bounded values.
- Because this is header-inline logic, misuse spreads silently across many call sites.

## Test/build signals
- Build signal: broad inclusion across Meson clock helpers makes this header a foundational compatibility point.
- Functional signal: correct PLL/divider rate computation depends on these helpers extracting and updating bitfields exactly.
