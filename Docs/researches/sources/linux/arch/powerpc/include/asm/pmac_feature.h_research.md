# Research: sources/linux/arch/powerpc/include/asm/pmac_feature.h

## Purpose
Defines the PowerMac feature-call interface, machine-type identifiers, MACIO controller state, and helper macros used to manage Apple-specific platform hardware.

## Important APIs/data structures
- `PMAC_TYPE_*` macros classify motherboard/platform families from PowerSurge through G5-era machines.
- `PMAC_MB_*` flags and `PMAC_FTR_*` selectors describe feature-call operations and board capabilities.
- `pmac_call_feature()` wraps `pmac_do_feature_call()`.
- `struct macio_chip` models MACIO instances, while `macio_chips[]`, `macio_find()`, `feature_lock`, `uninorth_node`, and `uninorth_base` expose global platform state.
- MMIO helper macros `MACIO_*` and `UN_*` encapsulate register access.

## Control flow
Platform code identifies the board type, initializes feature support, then issues feature calls to enable/reset devices, manage sleep/power behavior, manipulate GPIO, or coordinate AGP/MPIC handling. MACIO and UniNorth helpers provide the low-level register access used underneath.

## Dependencies
Includes `asm/macio.h` and `asm/machdep.h`, plus optional PCI and OF data structures through extern declarations.

## Integration points
Used by PowerMac platform setup, power management, device enablement, AGP coordination, and legacy Apple hardware support.

## Risks
Many selectors are board-family-specific and side-effectful. Using the wrong feature id or MACIO register mask can disable core devices or break sleep/resume behavior.

## Test/build signals
Signals include PowerMac builds, platform initialization, feature-call coverage for device power/reset, and sleep/resume or AGP handling on supported machines.
