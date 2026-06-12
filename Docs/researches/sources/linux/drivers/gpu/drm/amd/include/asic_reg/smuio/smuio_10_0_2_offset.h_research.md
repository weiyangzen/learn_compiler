# Research: sources/linux/drivers/gpu/drm/amd/include/asic_reg/smuio/smuio_10_0_2_offset.h

## Purpose
This generated AMDGPU register header defines SMUIO 10.0.2 register offsets and base-index selectors. It maps symbolic `mm...` names to addresses for SMUIO miscellaneous identification, reset/halt control, CCX time-counter control, software timers, interrupt handling, scratch registers, and SVI0 telemetry.

## Important APIs/Data Structures
- The file exports register offset macros such as `mmSMUIO_MCM_CONFIG`, `mmIP_DISCOVERY_VERSION`, `mmSMUIO_MP_RESET_INTR`, `mmSMUIO_SOC_HALT`, `mmPWR_VIRT_RESET_REQ`, and `mmSMUSVI0_TEL_PLANE0`.
- Every offset has a paired `<name>_BASE_IDX` macro, selecting the register aperture/base used by AMDGPU register helpers.
- Address blocks are documented inline as `smuio_smuio_misc_SmuSmuioDec`, `smuio_smuio_reset_SmuSmuioDec`, `smuio_smuio_ccxctrl_SmuSmuioDec`, `smuio_smuio_swtimer_SmuSmuioDec`, and `smuio_smuio_svi0_SmuSmuioDec`.
- Scratch registers `mmSCRATCH_REGISTER0` through `mmSCRATCH_REGISTER7` provide contiguous firmware/driver-visible storage in the miscellaneous block.
- Timer and interrupt registers include `mmPWR_DISP_TIMER_CONTROL`, `mmPWR_DISP_TIMER2_CONTROL`, `mmPWR_DISP_TIMER_GLOBAL_CONTROL`, and `mmPWR_IH_CONTROL`.

## Control Flow
This header has no runtime control flow. It supplies compile-time constants that register-access macros or helper functions expand when selecting which SMUIO 10.0.2 register to read or write.

## Dependencies
- The file has no direct `#include` dependencies and is guarded by `_smuio_10_0_2_OFFSET_HEADER`.
- It is designed to be paired with `smuio_10_0_2_sh_mask.h`, which defines the bit layout for these offsets.
- The offset values depend on the address-block comments and base indices; consumers depend on AMDGPU's register-access layer to interpret the base index correctly.

## Integration Points
- SMUIO initialization and discovery paths can read `mmIP_DISCOVERY_VERSION`, `mmSMUIO_MCM_CONFIG`, and `mmIO_SMUIO_PINSTRAP` to identify package, die, console, and strap state.
- Reset and halt handling can target `mmSMUIO_MP_RESET_INTR`, `mmSMUIO_SOC_HALT`, and `mmSMUIO_GFX_MISC_CNTL`.
- Time-counter synchronization can use the golden TSC increment/count and SOC/GFX shadow registers.
- Virtual reset and display timer interrupt paths can use the `PWR_*` timer and interrupt-handler offsets with the paired mask header.
- SVI0 voltage/current telemetry consumers can read `mmSMUSVI0_TEL_PLANE0` and `mmSMUSVI0_PLANE0_CURRENTVID`.

## Risks
- Offset/base-index pairs are inseparable; using the correct offset with the wrong `_BASE_IDX` can address the wrong aperture.
- SMUIO 10.0.2 offsets are ASIC-version-specific and should not be reused for nearby SMUIO versions without checking their generated headers.
- Some names are reused across SMUIO generations with different offsets, so include ordering and ASIC dispatch must select the matching version.
- Scratch registers are generic storage; collisions between firmware, driver, or diagnostic uses can corrupt coordination state.

## Test/Build Signals
- Compile-time signal is successful inclusion by SMUIO 10.0.2 consumers and successful resolution of `mm...` and `_BASE_IDX` names.
- Runtime signal is correct register access on matching hardware: valid discovery values, expected reset/halt behavior, working display timer interrupts, and plausible SVI0 telemetry.
- There are no standalone tests in this header; validation occurs through build coverage and ASIC-specific hardware initialization paths.
