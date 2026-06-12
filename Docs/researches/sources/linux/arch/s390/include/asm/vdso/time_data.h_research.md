# Research: sources/linux/arch/s390/include/asm/vdso/time_data.h

## Purpose

Provides a small s390 vDSO-facing interface for `time data`, exporting constants or helpers that user-mapped vDSO code depends on.

## Important APIs/Data Structures

- Primary data structures: `struct arch_vdso_time_data`.
- Key macros/constants: `__S390_ASM_VDSO_TIME_DATA_H`.
- Direct dependencies pulled into the interface: `<linux/types.h>`.

## Control Flow

The file participates in the vDSO fast path. User-mapped helper code includes these declarations first, attempts a purely userspace time/random/symbol operation, and only falls back to a real syscall when the fast-path contract says the vDSO cannot satisfy the request.

## Dependencies

It directly depends on `<linux/types.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

It integrates into the s390 vDSO build and runtime mapping path. Kernel build steps use it to shape the exported vDSO image, and userspace-facing helper code relies on the resulting constants and accessors for fast-path execution.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

Build health shows up in successful vDSO compilation/linking and in user-visible fast paths falling back to syscalls only when required by the contract. The source itself is 11 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
