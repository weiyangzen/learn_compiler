# Research: sources/linux/drivers/accel/ivpu/ivpu_debugfs.h

## Purpose
Exposes debugfs initialization for the IVPU driver while providing a no-op stub when `CONFIG_DEBUG_FS` is not enabled.

## Important APIs/Data Structures
- `void ivpu_debugfs_init(struct ivpu_device *vdev);` is the single public entry point.
- The `#else` inline version does nothing, allowing call sites to remain unconditional.

## Control Flow
Compile-time branching determines whether:
1. `ivpu_debugfs_init` resolves to the real initializer in `ivpu_debugfs.c`, or
2. It compiles to an empty stub.

## Dependencies
- Forward-declares `struct ivpu_device`.
- Couples to `ivpu_debugfs.c` and `Makefile` conditional object inclusion.

## Integration Points
- Called from the driver probe/init path in `ivpu_drv.c`.
- Lets the probe code stay simple while feature-gating debugfs support at build time.

## Risks
- Debug tooling silently disappears when `CONFIG_DEBUG_FS` is off, which can change observability without changing runtime code.
- The stub means tests relying on debugfs nodes must assert the config state explicitly.

## Test/Build Signals
- Build signal is clean compilation in both `CONFIG_DEBUG_FS=y` and disabled configurations.
- Runtime signal is the presence or absence of the driver's debugfs tree.
