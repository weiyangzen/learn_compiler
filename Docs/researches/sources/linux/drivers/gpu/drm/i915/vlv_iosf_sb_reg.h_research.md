# Research: sources/linux/drivers/gpu/drm/i915/vlv_iosf_sb_reg.h

## Purpose
This header centralizes IOSF sideband register offsets, bit masks, shifts, and encoded values for Valleyview/Cherryview i915 code.

## Important APIs/data structures
The file defines PUNIT/BUNIT/CCK register addresses and helper macros for power states, display pipe state fields, GPU frequency fuses/status, DDR frequency requests, turbo bias, DSI PLL, and CCK clock controls. Examples include `PUNIT_REG_PWRGT_CTRL`, `PUNIT_PWRGT_*()`, `PUNIT_REG_GPU_FREQ_REQ`, `IOSF_NC_FB_GFX_FREQ_FUSE`, `VLV_TURBO_SOC_OVERRIDE`, and `CCK_REG_DSI_PLL_CONTROL`.

## Control flow
There is no executable flow. Consumers use these constants to compose sideband reads/writes through `vlv_iosf_sb_*()` or other IOSF accessors.

## Dependencies
The header depends only on C preprocessor definitions and the including code's integer context.

## Integration points
It feeds VLV/CHV power management, frequency, display PLL, and clock control paths that address sideband units.

## Risks
Incorrect shifts or masks can silently program hardware fields incorrectly. Because the header contains raw hardware constants, validation mostly happens through platform behavior.

## Test/build signals
Build signal is successful inclusion by VLV/CHV platform code. Runtime signals include stable suspend/resume, display clock setup, and frequency/power transitions on affected hardware.
