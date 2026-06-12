# Research: sources/linux/drivers/gpu/drm/i915/i915_freq.c

## Purpose
This file decodes legacy front-side bus and memory frequency strap registers for older Intel graphics platforms. The returned frequencies are in kHz-like units used by display and memory-latency calculations.

## Important APIs/Data Structures
- `i9xx_fsb_freq()` decodes `CLKCFG` FSB strap values, with separate mappings for Pineview/mobile and desktop alternatives.
- `ilk_fsb_freq()` decodes Ironlake `CSIPLL0` FSB values.
- `ilk_mem_freq()` decodes Ironlake `DDRMPLL1` memory PLL values.

## Control Flow
Each function reads a register through uncore access, masks the relevant strap bits, and returns a hard-coded frequency. Unknown values are reported via `MISSING_CASE()` or `drm_dbg()` and return either a conservative default for i9xx FSB or zero for Ironlake FSB/memory frequency.

## Dependencies
The implementation depends on `i915_drv.h` platform predicates, uncore register reads, `intel_mchbar_regs.h` register definitions, and DRM debug logging.

## Integration Points
The functions are declared in `i915_freq.h` for display/memory code that needs platform frequency information. They are typically used on older generations where straps in MCHBAR or related registers describe FSB/DDR configuration.

## Risks
The code reads strap state, not necessarily a dynamically accurate operating frequency; comments explicitly note BIOSes may configure strap and actual FSB independently. Unknown values can produce zero or defaults, so callers must tolerate missing data. Register access requires the relevant MMIO/MCHBAR setup to have happened.

## Test/Build Signals
Compile coverage checks register definitions and declarations. Runtime validation is platform-specific: debug logs for unknown values indicate missing decode cases, while display memory calculations should remain stable on i9xx/Ironlake hardware.
