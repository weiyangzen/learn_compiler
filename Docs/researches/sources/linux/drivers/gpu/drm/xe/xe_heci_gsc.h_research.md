# Research: sources/linux/drivers/gpu/drm/xe/xe_heci_gsc.h

## Purpose
`xe_heci_gsc.h` declares the Xe-side GSC/CSC HECI auxiliary interface and interrupt forwarding API.

## Important APIs/Data Structures
- `GSC_IRQ_INTF(_x)` maps GSC HECI interface numbers to high interrupt bits.
- `CSC_IRQ_INTF(_x)` maps CSC HECI interface numbers to interrupt bits.
- `struct xe_heci_gsc` stores the `mei_aux_device` pointer and Linux IRQ descriptor number.
- Public functions initialize the auxiliary device and forward GSC or CSC IRQs.

## Control Flow
- Device init code calls `xe_heci_gsc_init` once feature flags are known.
- Interrupt code calls the relevant IRQ handler with an IIR value; handlers filter bits before forwarding.
- Cleanup is implemented in the C file through device-managed actions, not declared separately here.

## Dependencies
- Includes `<linux/types.h>` and forward-declares `struct xe_device` and `struct mei_aux_device`.
- The structure is intended to be embedded in `struct xe_device`.

## Integration Points
- Included by device initialization and interrupt handling code that needs to create or signal the MEI auxiliary device.
- The bit macros must match the GSC/CSC interrupt register layout used by top-level IRQ code.

## Risks
- Interface-number-to-bit mapping is intentionally asymmetric for GSC and CSC; callers must use the correct macro.
- The shared `xe_heci_gsc` state means GSCFI and CSCFI support must be interpreted with device feature flags.

## Test/Build Signals
- Build signals are header inclusion and prototype consistency with `xe_heci_gsc.c`.
- Runtime signals are successful HECI auxiliary registration and IRQ forwarding on supported devices.
