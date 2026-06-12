# Research: sources/linux/drivers/gpu/drm/i915/display/skl_watermark_regs.h

## Purpose

This header defines MMIO register addresses and bit fields for DBUF, MBUS, and watermark latency support used by Skylake-and-newer watermark code. It does not define per-plane watermark registers; those live in `skl_universal_plane_regs.h`.

## Important APIs/Data Structures

- MBUS pipe DBOX registers:
  - `PIPE_MBUS_DBOX_CTL(pipe)` plus `MBUS_DBOX_*` credit, back-to-back transaction, and regulation fields.
- Global MBUS registers:
  - `MBUS_UBOX_CTL`, `MBUS_BBOX_CTL_S1`, `MBUS_BBOX_CTL_S2`, and `MBUS_CTL`.
  - `MBUS_JOIN`, hashing mode fields, joined-pipe select fields, and translation throttle minimum fields including Xe3p variants.
- DBUF slice control:
  - `DBUF_CTL_S(slice)` maps DBUF slice indices to control registers.
  - `DBUF_POWER_REQUEST`, `DBUF_POWER_STATE`, tracker service fields, and minimum tracker fields for ADL-P+ and Xe3p.
- Latency registers:
  - `MTL_LATENCY_LP0_LP1`, `MTL_LATENCY_LP2_LP3`, `MTL_LATENCY_LP4_LP5`, and `MTL_LATENCY_SAGV`.
  - `LNL_PKG_C_LATENCY` with package C latency and added wake time fields.

## Control Flow

The header has no executable control flow. `skl_watermark.c` expands these macros while reading latency values, detecting DBUF slice power state, powering slices, programming MBUS joining, updating tracker ratios, and programming package C latency.

## Dependencies

It includes `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PIPE`, `_PICK`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`.

## Integration Points

- `intel_enabled_dbuf_slices_mask()` reads `DBUF_CTL_S()` and `DBUF_POWER_STATE`.
- DBUF slice power sequencing writes the `DBUF_POWER_REQUEST` bit through helpers in the watermark implementation.
- MBUS update paths program `PIPE_MBUS_DBOX_CTL()` and `MBUS_CTL`.
- Latency initialization reads MTL latency registers; package C latency programming writes `LNL_PKG_C_LATENCY`.

## Risks

- DBUF slice numbering changed in display 13 while addresses stayed compatible. The header intentionally uses zero-based naming for all platforms; consumers must not mix that with old BSpec S1/S2 terminology incorrectly.
- MBUS translation throttle fields differ for display 20+ and Xe3p+, so the caller must choose the matching field mask.
- Credit and latency fields are hardware-facing limits; bad values can produce underruns, power-state failures, or package C latency misprogramming.

## Test/Build Signals

- Build catches missing or misspelled macro use.
- Runtime signals include DBUF power-state mismatches, MBUS join debug logs, watermark latency printouts, and package C latency behavior under VRR/flip queue conditions.
- No build or test command was run for this documentation-only research item.
