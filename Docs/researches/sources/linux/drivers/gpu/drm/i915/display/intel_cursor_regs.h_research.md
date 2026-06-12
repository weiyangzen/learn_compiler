# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cursor_regs.h

## Purpose
This register header defines the MMIO addresses and bitfields used to program i915 cursor planes. It covers legacy cursor control/base/position/size registers, newer cursor modes and pipe selection fields, cursor FBC controls, Skylake+ watermark and buffer allocation registers, and Tigerlake+ selective-fetch cursor control.

## Important APIs and Data Structures
- Register address macros include `CURCNTR()`, `CURBASE()`, `CURPOS()`, `CURPOS_ERLY_TPT()`, `CURSIZE()`, `CUR_FBC_CTL()`, `CUR_CHICKEN()`, `CURSURFLIVE()`, `CUR_WM()`, `CUR_WM_SAGV()`, `CUR_WM_SAGV_TRANS()`, `CUR_WM_TRANS()`, `CUR_BUF_CFG()`, and `SEL_FETCH_CUR_CTL()`.
- Control bitfields include old-style `CURSOR_ENABLE`, `CURSOR_PIPE_GAMMA_ENABLE`, stride/format fields, and new-style `MCURSOR_*` mode, rotation, CSC/gamma, trickle-feed, pipe select, and arbitration-slot fields.
- Position helpers encode signed X/Y cursor coordinates through `CURSOR_POS_X_SIGN`, `CURSOR_POS_Y_SIGN`, `CURSOR_POS_X()`, and `CURSOR_POS_Y()`.
- Watermark and DDB helpers encode cursor watermark lines/blocks, enable/ignore-lines bits, and cursor buffer start/end entries.

## Control Flow
- This file has no runtime control flow. Its macros are expanded by cursor programming code when reading or writing display MMIO registers.
- Address selection is pipe-relative through `_MMIO_CURSOR2()` and `_MMIO_PIPE()` helper macros from `intel_display_reg_defs.h`.

## Dependencies
- Includes `intel_display_reg_defs.h` for `REG_BIT`, `REG_GENMASK`, `REG_FIELD_PREP`, `_MMIO`, `_PIPE`, `_MMIO_PIPE`, and `_MMIO_CURSOR2`.
- It is consumed directly by `intel_cursor.c` for register writes and error capture.

## Integration Points
- Legacy i845/i865 code uses old-style control, base, position, and size definitions.
- i9xx+ code uses `MCURSOR_*` control fields plus `CUR_FBC_CTL()` where available.
- Skylake+ watermark programming uses `CUR_WM*` and `CUR_BUF_CFG()`.
- PSR2 selective fetch uses `SEL_FETCH_CUR_CTL()` and early transport position register definitions.

## Risks
- Incorrect field masks or address offsets can corrupt unrelated display registers.
- The stride helper assumes valid 256/512/1024/2048-byte cursor strides through `ffs(stride) - 9`; callers must validate stride before encoding.
- Register comments note generation constraints; using a field on the wrong display version can be ignored or harmful.
- `CUR_BUF_END_MASK` reserves enough bits for several generations, so callers must still respect platform-specific DDB limits.

## Test and Build Signals
- Build signal is successful macro expansion in cursor and watermark code.
- Runtime signals include correct cursor enable/disable, movement, shape updates, FBC cursor height programming, watermark programming, and PSR2 selective-fetch behavior.
- Register-level validation can compare captured `CURCNTR`, `CURBASE`, and `CURSURFLIVE` values against programmed cursor state.
