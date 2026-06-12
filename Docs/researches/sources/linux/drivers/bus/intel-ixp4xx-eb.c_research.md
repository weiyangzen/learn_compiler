# Research: sources/linux/drivers/bus/intel-ixp4xx-eb.c

## Purpose
Programs Intel IXP4xx expansion-bus chipselect timing/size registers from device tree and populates child devices behind the external bus window.

## Important APIs/data structures
- `struct ixp4xx_eb`: driver state with regmap access, detected bus base, and family flags for 42x/43x behavior.
- `struct ixp4xx_exp_tim_prop`: metadata table for mapping DT properties to timing-register bitfields.
- `ixp4xx_exp_setup_chipselect()`: reads, modifies, and writes one CS timing register, recursively handling devices spanning multiple CS windows.
- `ixp4xx_exp_setup_child()`: parses a child `reg` property, aggregates required CS sizes, and configures each used CS.
- `ixp4xx_exp_probe()`: acquires the regmap, derives bus base, prints fuse-derived 43x speed info, configures all child chipselects, then populates children.

## Control flow
- Probe allocates state, determines SoC family from compatible string, fetches the controller regmap, reads the config register to decide whether the expansion bus is at boot or normal base, and optionally prints 43x speed fuse data.
- For each child node:
  - parse all `reg` tuples
  - compute the largest needed size per chipselect based on offset+length within that CS window
  - call `ixp4xx_exp_setup_chipselect()` for each populated CS
- `ixp4xx_exp_setup_chipselect()`:
  - validates CS index against family limits
  - rounds the requested size up to supported powers of two
  - updates timing and mode bits from DT properties using `ixp4xx_exp_tim_props`
  - optionally sets cycle type
  - forces `CS_EN`
  - writes the final register value
  - recurses for multi-window devices larger than 16 MiB
- After configuration, children are populated with `of_platform_default_populate()`.

## Dependencies
- Regmap/syscon binding for controller register access.
- OF property parsing and platform-child population.
- Bitfield helpers, `roundup_pow_of_two()`, and `ilog2()` for CS sizing.

## Integration points
- Child devices depend on this driver to establish the correct memory timing and size decode before they probe.
- Compatible strings distinguish 42x/43x/45x/46x variants, but register behavior is partly specialized for 42x/43x.

## Risks
- DT property values are only range-checked locally; incorrect board data can still program unstable bus timings.
- Recursive CS expansion for large devices assumes contiguous successive chipselect mapping.
- Some register bits are family-specific and the comments warn that touching certain 43x-only bits on 42x is dangerous.
- The driver preserves unspecified boot defaults rather than zeroing everything, which is pragmatic but can complicate reproducibility.

## Test/build signals
- Probe logs the expansion-bus base, pre/post CS configuration details, and optional speed information.
- Validation is practical: attached flash or external devices become accessible with correct timing after probe.
- There are no dedicated tests; runtime logging is the main observability aid.
