# Research: sources/linux/arch/riscv/include/asm/Kbuild

## Purpose
This build metadata file tells the kernel header export logic which RISC-V asm headers are arch-specific and which should fall back to generic implementations. It affects what gets installed or generated for downstream compilation rather than contributing runtime code.

## Important APIs and Data Structures
- `syscall-y` enumerates generated syscall table headers such as `syscall_table_32.h`, `syscall_table_64.h`.
- `generic-y` delegates many asm headers to generic implementations, including `early_ioremap.h`, `flat.h`, `fprobe.h`, `kvm_para.h`, `mmzone.h`, `mcs_spinlock.h`, `parport.h`, `spinlock_types.h`.

## Control Flow
There is no runtime control flow. The build system consumes the variable assignments when preparing exported headers and generated syscall table includes.

## Dependencies
- There are no direct includes in this file, so its dependencies are mostly the preprocessor, build system, and consumers that expect the header name to exist.

## Integration Points
This file integrates with the kernel header-export and generated-header pipeline. Any consumer of installed or generated RISC-V asm headers is downstream of the choices encoded here.

## Risks
- The dominant risk is contract drift: most of the surface here is consumed indirectly through inlining, macro expansion, or transitive inclusion.

## Test and Build Signals
- Build signal: header-export and generated-header steps are the first validation points for these assignments.
- Regression signal: a wrong mapping here typically surfaces as missing headers or compile failures in arch or userspace-header builds.
