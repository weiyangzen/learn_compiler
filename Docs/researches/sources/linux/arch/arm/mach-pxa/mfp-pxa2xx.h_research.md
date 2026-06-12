# Research: sources/linux/arch/arm/mach-pxa/mfp-pxa2xx.h

## Purpose
- Configuration-format header for PXA2xx MFP descriptors. It encodes pin direction, low-power behavior, wakeup flags, and convenience macros used by board files.

## Important APIs/Data Structures
- Prominent symbols in this file include `pxa2xx_mfp_config`, `pxa2xx_mfp_set_lpm`, `gpio_set_wake`, `MFP_DIR_IN`, `MFP_DIR_OUT`, `MFP_DIR_MASK`, `MFP_DIR`, `MFP_LPM_CAN_WAKEUP`, `MFP_LPM_KEEP_OUTPUT`, `WAKEUP_ON_EDGE_RISE`.
- The MFP headers encode pin muxing and low-power behavior as packed configuration words rather than imperative code, so board files pass arrays of descriptors into generic helpers.

## Control Flow
- This header has no runtime control flow of its own. Its effect is indirect: including translation units use these macros and prototypes to decide register layout, pin setup, IRQ numbering, or restart/PM behavior.

## Dependencies
- External dependencies are mostly Linux core headers for `linux/soc/pxa/mfp.h`.

## Integration Points
- The integration surface is primarily compile-time: other machine sources include this file's declarations and macros to stay in sync.

## Risks
- Header drift is a real risk: a stale macro or prototype silently propagates wrong register offsets or ABI expectations into every consumer at compile time.

## Test/Build Signals
- This file mostly contributes compile-time definitions, so the main signal is clean compilation by the architecture build that includes it.
