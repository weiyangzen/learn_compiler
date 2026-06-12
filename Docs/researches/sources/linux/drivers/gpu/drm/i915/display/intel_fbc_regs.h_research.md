# Research: sources/linux/drivers/gpu/drm/i915/display/intel_fbc_regs.h

## Purpose
Defines MMIO register addresses and bit fields for legacy FBC, DPFC-style FBC, dirty-rect support, render-state nuke registers, and newer system-cache configuration.

## Important APIs/Data Structures
- Legacy registers include `FBC_CFB_BASE`, `FBC_LL_BASE`, `FBC_CONTROL`, `FBC_COMMAND`, `FBC_STATUS`, `FBC_CONTROL2`, `FBC_FENCE_OFF`, `FBC_MOD_NUM`, and `FBC_TAG()`.
- DPFC registers include `DPFC_CB_BASE`, `ILK_DPFC_*`, `DPFC_CONTROL`, `DPFC_STATUS`, `DPFC_STATUS2`, `DPFC_FENCE_YOFF`, and `DPFC_CHICKEN`.
- Newer support includes `GLK_FBC_STRIDE`, `XE3_FBC_DIRTY_RECT`, `XE3_FBC_DIRTY_CTL`, `MSG_FBC_REND_STATE`, and `XE3P_LPD_FBC_SYS_CACHE_USAGE_CFG`.
- Bit helpers use `REG_BIT`, `REG_GENMASK`, and `REG_FIELD_PREP` for field construction.

## Control Flow
No executable control flow. The macro groups encode which bits the implementation uses when enabling/disabling compression, selecting planes, fences, limits, false color, dirty rectangles, stride overrides, nuke commands, and cache usage.

## Dependencies
Includes `intel_display_reg_defs.h` for `_MMIO`, `_MMIO_PIPE`, and register bit helpers. Consumers depend on platform feature checks to select valid registers.

## Integration Points
Used primarily by `intel_fbc.c` and underrun debug code that reads FBC-specific underrun status. It is the binding layer between FBC policy and hardware programming.

## Risks
Incorrect bit masks or address macros directly affect display memory compression and can produce corruption, underruns, or register writes to the wrong pipe/FBC instance. Several fields are generation-specific despite sharing names or bit positions.

## Test/Build Signals
Build coverage catches missing macro dependencies. Runtime signals are successful FBC enable/disable, compression status reads, false-color debugfs behavior, dirty-rect updates on supporting platforms, and absence of FBC-related underrun or corruption logs.
