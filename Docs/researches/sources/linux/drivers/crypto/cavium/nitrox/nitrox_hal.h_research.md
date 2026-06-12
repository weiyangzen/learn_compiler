# Research: sources/linux/drivers/crypto/cavium/nitrox/nitrox_hal.h

## Purpose
- Declares the Nitrox hardware-configuration entry points used by probe, recovery, and SR-IOV control code.

## Important APIs/Data Structures
- Exposes per-unit configuration functions, queue enable helpers, LBC invalidation, PF/VF mode configuration, hardware-info discovery, and mailbox interrupt mask control.

## Control Flow
- Header-only declaration file with no runtime logic.

## Dependencies
- Includes `nitrox_dev.h` for `struct nitrox_device` and `enum vf_mode`.

## Integration Points
- Implemented by `nitrox_hal.c`.
- Included by ISR and likely the main probe code so hardware setup and recovery can call the same helpers.

## Risks
- The breadth of this interface means callers depend on side-effect-heavy routines whose ordering constraints are not visible in the prototypes alone.

## Test/Build Signals
- Build signal: consumers of HAL functionality compile against this declaration set.
- Runtime signal: actual behavior is provided by `nitrox_hal.c`; this file mainly ensures interface consistency.
