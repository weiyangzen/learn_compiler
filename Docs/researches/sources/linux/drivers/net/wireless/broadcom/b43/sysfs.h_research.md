# Research: sources/linux/drivers/net/wireless/broadcom/b43/sysfs.h

## Purpose
`sysfs.h` exposes the b43 sysfs lifecycle hooks used to create and remove device attributes.

## Important APIs/Data Structures
- Forward declares `struct b43_wldev`.
- Declares `b43_sysfs_register(struct b43_wldev *dev)`.
- Declares `b43_sysfs_unregister(struct b43_wldev *dev)`.

## Control Flow
The header has no runtime logic. It lets device setup code register sysfs attributes once a b43 device is initialized and unregister them during teardown.

## Dependencies
- Uses forward declaration only, avoiding a direct include of the larger b43 core headers.
- Implementation in `sysfs.c` supplies actual sysfs/device dependencies.

## Integration Points
- b43 initialization integrates through `b43_sysfs_register()`.
- b43 removal or shutdown integrates through `b43_sysfs_unregister()`.
- The exported lifecycle hooks currently manage the `interference` attribute implemented in `sysfs.c`.

## Risks
- The header does not express that registration expects an initialized device; callers must follow the implementation's state assumption.
- Callers must pair register and unregister to avoid stale sysfs files.

## Test/Build Signals
- Header guard `B43_SYSFS_H_` prevents duplicate declarations.
- Successful build validates prototype consistency with `sysfs.c`.
- Runtime validation is sysfs attribute creation/removal during device lifecycle.
