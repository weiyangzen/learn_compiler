# Research: sources/linux/arch/s390/include/asm/vdso.h

## Purpose

Defines top-level s390 vDSO sizing/version constants and exposes the vDSO CPU-init hook.

## Important APIs/Data Structures

- Key macros/constants: `__S390_VDSO_H__`, `__VDSO_PAGES`, `VDSO_VERSION_STRING`.
- Callable helpers or declarations: `vdso_getcpu_init`.
- Direct dependencies pulled into the interface: `<vdso/datapage.h>`.

## Control Flow

The file participates in the vDSO fast path. User-mapped helper code includes these declarations first, attempts a purely userspace time/random/symbol operation, and only falls back to a real syscall when the fast-path contract says the vDSO cannot satisfy the request.

## Dependencies

It directly depends on `<vdso/datapage.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

It integrates into the s390 vDSO build and runtime mapping path. Kernel build steps use it to shape the exported vDSO image, and userspace-facing helper code relies on the resulting constants and accessors for fast-path execution.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

Build health shows up in successful vDSO compilation/linking and in user-visible fast paths falling back to syscalls only when required by the contract. The source itself is 17 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
