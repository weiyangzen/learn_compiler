# Research: sources/linux/include/linux/const.h

## Purpose
Provides the kernel include wrapper for constant-expression helper macros shared with the vDSO.

## Important APIs/Data Structures
This header exports whatever constant helpers are defined by `<vdso/const.h>` and adds only the `_LINUX_CONST_H` include guard.

## Control Flow
There is no runtime or compile-time branching beyond the include guard. Consumers include this header and receive the vDSO constant macro definitions.

## Dependencies
The only dependency is `<vdso/const.h>`, which owns the actual helper definitions and must remain usable in both kernel and vDSO contexts.

## Integration Points
Kernel headers can include `linux/const.h` instead of reaching into the vDSO include path directly, keeping constant helpers available through a stable Linux include path.

## Risks
Any incompatibility in the wrapped vDSO header propagates to kernel consumers. Because the file is intentionally tiny, adding kernel-only dependencies here would risk breaking vDSO-shared usage assumptions.

## Test/Build Signals
A normal kernel build that includes constant helpers through `linux/const.h` validates the wrapper. vDSO-related builds are useful to ensure the underlying header remains dual-use.
