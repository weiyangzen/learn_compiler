# Research: sources/linux/drivers/gpu/drm/i915/display/intel_cmtg_regs.h

## Purpose
`intel_cmtg_regs.h` defines the small set of CMTG MMIO registers and bit fields needed by the current driver to disable inherited CMTG state.

## Important APIs and Data Structures
- `CMTG_CLK_SEL` is the clock-selection register used to mark CMTG clocks disabled.
- `CMTG_CLK_SEL_A_MASK`, `CMTG_CLK_SEL_A_DISABLED`, `CMTG_CLK_SEL_B_MASK`, and `CMTG_CLK_SEL_B_DISABLED` define A/B clock-select fields.
- `TRANS_CMTG_CTL_A` and `TRANS_CMTG_CTL_B` are the CMTG control registers.
- `CMTG_ENABLE` is the enable bit in each CMTG control register.

## Control Flow
`intel_cmtg.c` reads `TRANS_CMTG_CTL_A/B` to detect enabled CMTGs. When disabling, it clears `CMTG_ENABLE` in the active control registers and then clears/sets the corresponding fields in `CMTG_CLK_SEL` to the disabled encoding.

## Dependencies
The header depends on `intel_display_reg_defs.h` for `_MMIO()`, `REG_BIT()`, `REG_GENMASK()`, and `REG_FIELD_PREP()`.

## Integration Points
These macros are consumed by the CMTG sanitization implementation. They complement transcoder secondary-mode bits defined outside this header in the broader display register set.

## Risks
Incorrect offsets or masks would affect clock selection or timing-generator control registers directly. The current register set is sufficient only for minimal disable/sanitize behavior; future full CMTG support would need additional timing and synchronization register definitions.

## Test and Build Signals
Build coverage checks macro availability and include compatibility. Runtime validation is that CMTG A/B enable bits clear and clock-select fields are programmed to disabled during sanitization on supported platforms.
