# Research: sources/linux/arch/s390/include/asm/runtime-const.h

## Purpose

Provides helpers that patch selected kernel instructions or data slots with runtime-detected constants on s390.

## Important APIs/Data Structures

- Key macros/constants: `_ASM_S390_RUNTIME_CONST_H`, `runtime_const_ptr(sym)`, `runtime_const_shift_right_32(val, sym)`, `runtime_const_init(type, sym)`.
- Direct dependencies pulled into the interface: `<linux/uaccess.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/uaccess.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 77 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
