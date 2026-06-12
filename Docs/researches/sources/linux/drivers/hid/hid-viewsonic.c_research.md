# Research: sources/linux/drivers/hid/hid-viewsonic.c

## Purpose
Replaces the broken ViewSonic/signotec PD1011 signature pad report descriptor with a fixed digitizer descriptor.

## Important APIs/Data Structures
- `PD1011_RDESC_ORIG_SIZE`: expected original descriptor size guard.
- `pd1011_rdesc_fixed[]`: fixed stylus/digitizer descriptor with X/Y, in-range, tip switch, and pressure fields.
- `viewsonic_report_fixup()`: product-specific descriptor replacement callback.
- `viewsonic_devices[]`: matches ViewSonic PD1011 and signotec-branded PD1011 IDs.

## Control Flow
When HID core requests a descriptor fixup, the callback checks the product ID and whether the original descriptor size equals 408. Matching descriptors are replaced by `pd1011_rdesc_fixed` with the size updated; all other descriptors are returned unchanged.

## Dependencies
- HID report fixup callback.
- ViewSonic/signotec device IDs from `hid-ids.h`.
- Linux HID and module infrastructure.

## Integration Points
- Runs before HID descriptor parsing so generic digitizer handling can create correct input devices.
- Supports two vendor IDs for the same PD1011 hardware family.

## Risks
- Size-only validation inside the product switch is coarse; descriptor changes with the same size could be replaced incorrectly.
- If firmware changes the descriptor size, the fixup will be skipped even if still needed.
- The fixed descriptor is static, so any hardware calibration differences must fit the encoded logical/physical maxima.

## Test/Build Signals
- Build validates descriptor array and HID registration.
- Runtime validation is HID parse success and correct stylus position/pressure events on PD1011 hardware.
