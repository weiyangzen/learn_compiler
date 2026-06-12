# Research: sources/linux/arch/m68k/include/asm/mac_via.h

## Purpose
Defines the Macintosh VIA/RBV register layout, bit meanings, and interrupt helper API for classic Mac68k systems.

## Important APIs/Data Structures
- Publishes base addresses for VIA1, VIA2, and RBV, along with extensive bit definitions for port A/B meanings, NuBus interrupt bits, video and power-control lines, and register offsets like `vIFR`, `vIER`, and `vBufA`.
- Exports `via1`, `via2`, `rbv_present`, `via_alt_mapping`, interrupt management hooks, and helpers like `via1_set_head()` and `via2_scsi_drq_pending()`.

## Control Flow
- Platform code chooses VIA or RBV access patterns, then IRQ code uses the register offsets and enable/flag helpers to manage cascaded Mac interrupt sources.
- Driver code may also manipulate sideband hardware functions like floppy head select or cache/power bits via port registers.

## Dependencies
- Depends on Macintosh-specific machine detection and interrupt plumbing.

## Integration Points
- Central to ADB, RTC, NuBus, floppy, power, video-page, and general interrupt handling on many Mac68k machines.
- Closely coupled with `macints.h`, `macintosh.h`, and platform IRQ setup.

## Risks
- The comments note model-dependent bit repurposing and incomplete documentation, so code must branch carefully by machine type.
- Direct register-bit usage without abstraction can easily conflate VIA, RBV, and OSS behavior.

## Test/Build Signals
- Build signal is successful Mac68k IRQ and peripheral support using the exported helpers.
- Runtime validation includes VIA interrupt dispatch, ADB/RTC function, NuBus cascading, and model-specific control-bit behavior.
