# Research: sources/linux/arch/openrisc/include/asm/Kbuild

## Purpose
This Kbuild file declares which OpenRISC header artifacts are exported or generated, so the architecture include tree stays synchronized with the build system.

## Important APIs/Data Structures
- Exports or generates headers such as `extable.h`, `kvm_para.h`, `parport.h`, `spinlock_types.h`, `spinlock.h`, `qrwlock_types.h`.

## Control Flow
- Kbuild reads the header export lists top-to-bottom and propagates entries like `extable.h`, `kvm_para.h`, `parport.h`, `spinlock_types.h`, `spinlock.h`, `qrwlock_types.h` into generated or installed include trees.

## Dependencies
- Header-install behavior depends on the exported names `extable.h`, `kvm_para.h`, `parport.h`, `spinlock_types.h`, `spinlock.h`, `qrwlock_types.h`.

## Integration Points
- This header is part of the OpenRISC architecture interface exported through `sources/linux/arch/openrisc/include/asm/Kbuild` and selected by `sources/linux/arch/openrisc/Makefile`.

## Risks
- A wrong object list or exported-header entry can silently drop required code or publish the wrong ABI surface to downstream builds.
- Configuration mistakes here tend to appear as link failures, missing symbols, or architecture features that compile out unexpectedly.

## Test/Build Signals
- `headers_install` or generated-header steps should expose `extable.h`, `kvm_para.h`, `parport.h`, `spinlock_types.h`, `spinlock.h`, `qrwlock_types.h`.
