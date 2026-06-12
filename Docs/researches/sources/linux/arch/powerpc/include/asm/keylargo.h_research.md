# Research: sources/linux/arch/powerpc/include/asm/keylargo.h

## Purpose
Defines register offsets and feature-control bits for Apple KeyLargo, Pangea, Intrepid, K2, and related I/O controller variants. It is a platform register catalog for PowerMac device power, clocks, GPIOs, and media-bay control.

## Important APIs/Data Structures
- Offsets include `KEYLARGO_FCR*`, `KEYLARGO_MBCR`, GPIO ranges, K2 extra FCRs, and many GPIO-specific symbolic offsets.
- Bit definitions `KL*`, `K2_*`, and `SH_*` cover serial, USB, audio, IDE, GMAC, SATA, PLL, wake, GPIO, and media-bay control.
- `KL_PANGEA_REV` helps distinguish Pangea revisions from classic KeyLargo.

## Control Flow
- No executable code is provided here.
- Platform code uses these offsets and masks to read or write controller registers for device enablement, reset sequencing, clock gating, wake configuration, and GPIO signaling.

## Dependencies
- Kernel-only inclusion plus surrounding PowerMac MMIO code for actual access.

## Integration Points
- Used by PowerMac platform support, USB/audio/IDE/SCC drivers, CPU reset paths, PMU signaling, and media-bay management on Apple hardware.

## Risks
- The header spans multiple closely related chip variants with overlapping or repurposed bits.
- Some fields have uncertain or board-specific semantics, which increases the chance of incorrect reuse.

## Test/Build Signals
- Build-time coverage is limited because this is definition-heavy.
- Runtime validation requires correct device power/reset behavior across multiple Apple chipset families.
