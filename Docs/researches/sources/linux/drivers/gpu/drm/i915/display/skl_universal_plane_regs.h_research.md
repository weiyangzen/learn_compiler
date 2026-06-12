# Research: sources/linux/drivers/gpu/drm/i915/display/skl_universal_plane_regs.h

## Purpose

This header defines MMIO register selectors and bit fields for Skylake-and-newer universal plane programming. It provides address-generation macros for per-pipe/per-plane registers, plane control fields, surface/offset/stride/size registers, color keying, AUX surface registers, color/CUS/CSC/gamma registers, watermark/DDB registers, selective fetch registers, and pixel normalizer registers.

## Important APIs/Data Structures

- Address helpers:
  - `_SKL_PLANE()`, `_SKL_PLANE_DW()`, `_MMIO_SKL_PLANE()`, and `_MMIO_SKL_PLANE_DW()` map pipe/plane pairs to register addresses.
  - `_SEL_FETCH()` and `_MMIO_SEL_FETCH()` select selective-fetch registers for planes 1, 2, 5, and 6.
- Core plane registers and fields:
  - `PLANE_CTL()`, `PLANE_STRIDE()`, `PLANE_POS()`, `PLANE_SIZE()`, `PLANE_SURF()`, `PLANE_OFFSET()`, `PLANE_SURFLIVE()`.
  - `PLANE_CTL_*` fields encode enable, format, RGB order, YUV order/range/CSC, tiling, compression, alpha, async flip, reflection, and rotation.
- AUX/CCS and color registers:
  - `PLANE_AUX_DIST()`, `PLANE_AUX_OFFSET()`, `PLANE_CC_VAL()`.
  - `PLANE_CUS_CTL()`, `PLANE_COLOR_CTL()`, input CSC, plane CSC, pre/post CSC gamma index/data registers.
- Watermark and DDB registers:
  - `PLANE_WM()`, `PLANE_WM_SAGV()`, `PLANE_WM_SAGV_TRANS()`, `PLANE_WM_TRANS()`, `PLANE_NV12_BUF_CFG()`, `PLANE_BUF_CFG()`, and `PLANE_MIN_BUF_CFG()`.
  - `PLANE_WM_*`, `PLANE_BUF_*`, and `PLANE_MIN_*` fields encode enable, line/block counts, DDB ranges, and Xe3+ automatic minimum allocation.
- Selective fetch and normalizer:
  - `SEL_FETCH_PLANE_CTL/POS/SIZE/OFFSET()` and `PLANE_PIXEL_NORMALIZE()`.

## Control Flow

The header has no executable control flow. Its macros are expanded by plane update/disable paths and watermark programming to produce MMIO addresses and packed register values. The generation-specific behavior is expressed through comments and separate fields that callers choose conditionally.

## Dependencies

It includes `intel_display_reg_defs.h` for `_MMIO`, `_PIPE`, `_PLANE`, `_PICK`, `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP`. The main consumers in this work item are `skl_universal_plane.c` and `skl_watermark.c`.

## Integration Points

- `skl_universal_plane.c` uses these definitions to program plane control, source geometry, surface addresses, AUX distance, color controls, CSC/gamma, selective fetch, and pixel normalization.
- `skl_watermark.c` reads and writes plane watermark and DDB registers through `PLANE_WM*`, `PLANE_BUF_CFG`, `PLANE_NV12_BUF_CFG`, and `PLANE_MIN_BUF_CFG`.
- Cursor registers are not defined here; watermark code combines these plane definitions with cursor register headers.

## Risks

- Several fields are generation-specific or overloaded. Examples include `PLANE_CTL_PIPE_GAMMA_ENABLE` versus arb slots, `PLANE_CTL_PLANE_GAMMA_DISABLE` versus clear-color disable, and Yf tiling versus tile4.
- Address selection macros assume the plane numbering and pipe register spacing expected by the hardware. Adding new planes or changing selective-fetch eligibility requires careful macro updates.
- Register masks must match the hardware width. DDB start/end fields are documented as growing from 10 to 13 bits across generations, so callers must avoid programming values beyond supported hardware limits.

## Test/Build Signals

- Build failures in users are the primary signal for bad macro names or type issues.
- Runtime signals include plane programming mismatches, display underruns, failed selective fetch, wrong color conversion, or hardware state verification failures from watermark code.
- No build or test command was run for this documentation-only research item.
