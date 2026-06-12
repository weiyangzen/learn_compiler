# Research: sources/linux/drivers/gpu/drm/xe/xe_force_wake_types.h

## Purpose
`xe_force_wake_types.h` defines forcewake domain IDs, domain bitmasks, and the data structures used for GT power-domain wake management.

## Important APIs/data structures
`enum xe_force_wake_domain_id` enumerates GT, render, media placeholder, VDBOX0-7, VEBOX0-3, and GSC domains. `enum xe_force_wake_domains` maps those IDs to bit masks plus `XE_FORCEWAKE_ALL`. `struct xe_force_wake_domain` stores ID, control/ack registers, write value, mask, and refcount. `struct xe_force_wake` stores the GT pointer, spinlock, awake/initialized masks, and domain array.

## Control flow
The file is declarative. Runtime code initializes register addresses for domains present on a GT, then uses the masks and refcounts to coordinate wake/sleep transitions.

## Dependencies
It includes Linux mutex/types and Xe register definitions. Although it includes mutex, the structures here use a spinlock for forcewake state.

## Integration points
`struct xe_gt` power-management state embeds or points to these types. Forcewake callers use the bitmask enum values to request domains.

## Risks
The `XE_FORCEWAKE_ALL` value is a sentinel bit beyond real domain IDs, not an initialized domain. Domain IDs and bitmasks must remain aligned with the register initialization logic in `xe_force_wake.c`.

## Test/build signals
Build coverage checks enum/array consistency. Runtime signals include initialized-domain masks and correct refcounted wake/sleep behavior.
