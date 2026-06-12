# Research: sources/linux/drivers/gpu/drm/xe/xe_uc_debugfs.h

## Purpose
`xe_uc_debugfs.h` declares the debugfs registration entry point for Xe microcontrollers.

## Important APIs/Data Structures
The header forward-declares `struct dentry` and `struct xe_uc`, and declares `xe_uc_debugfs_register()`.

## Control Flow
No control flow is present. The header provides a single registration API.

## Dependencies
There are no heavy includes, which keeps debugfs consumers decoupled from uC internals.

## Integration Points
Driver debugfs setup includes this header to create the uC debugfs subtree.

## Risks
Callers need a valid parent dentry and initialized `xe_uc` object; the header cannot enforce either.

## Test/Build Signals
Compile-time prototype consistency and runtime debugfs directory creation validate the API.
