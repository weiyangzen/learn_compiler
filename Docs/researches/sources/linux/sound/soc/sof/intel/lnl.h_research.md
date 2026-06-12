# Research: sources/linux/sound/soc/sof/intel/lnl.h

## Purpose
This header declares Lunar Lake-specific DSP status and error register offsets used by LNL and later ACE-derived descriptors.

## Important APIs and Data Structures
- `LNL_DSP_REG_HFDSC` identifies the DSP core0 status register.
- `LNL_DSP_REG_HFDEC` identifies the DSP core0 error register.
- The include guard `__SOF_INTEL_LNL_H` prevents duplicate inclusion.

## Control Flow
There is no runtime control flow. The constants are consumed by platform descriptors to select the ROM status register used by boot and debug code.

## Dependencies
The header has no external includes. It assumes consumers include the normal Linux types/macros they need separately.

## Integration Points
`lnl.c` and `nvl.c` use `LNL_DSP_REG_HFDSC` as `rom_status_reg`. The values feed generic boot polling and dump logic in MTL/HDA code paths.

## Risks
Incorrect offsets would cause boot polling and error reporting to read the wrong DSP registers, resulting in false firmware boot failures or misleading diagnostics.

## Test and Build Signals
Build validation is simple include coverage. Runtime signals are successful firmware boot polling and correct status/error dump output on Lunar Lake-derived platforms.
