# Research: sources/linux/arch/s390/include/asm/vdso/gettimeofday.h

## Purpose

Provides a small s390 vDSO-facing interface for `gettimeofday`, exporting constants or helpers that user-mapped vDSO code depends on.

## Important APIs/Data Structures

- Key macros/constants: `ASM_VDSO_GETTIMEOFDAY_H`, `VDSO_HAS_TIME`, `VDSO_HAS_CLOCK_GETRES`, `VDSO_DELTA_NOMASK`.
- Direct dependencies pulled into the interface: `<asm/syscall.h>`, `<asm/timex.h>`, `<asm/unistd.h>`, `<linux/compiler.h>`.

## Control Flow

The file participates in the vDSO fast path. User-mapped helper code includes these declarations first, attempts a purely userspace time/random/symbol operation, and only falls back to a real syscall when the fast-path contract says the vDSO cannot satisfy the request.

## Dependencies

It directly depends on `<asm/syscall.h>`, `<asm/timex.h>`, `<asm/unistd.h>`, `<linux/compiler.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

It integrates into the s390 vDSO build and runtime mapping path. Kernel build steps use it to shape the exported vDSO image, and userspace-facing helper code relies on the resulting constants and accessors for fast-path execution.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

Build health shows up in successful vDSO compilation/linking and in user-visible fast paths falling back to syscalls only when required by the contract. The source itself is 41 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
