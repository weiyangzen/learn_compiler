# Research: sources/linux/arch/s390/include/asm/sysinfo.h

## Purpose

Defines the s390 system-information block layouts and machine-characteristic records returned by firmware and low-level discovery paths.

## Important APIs/Data Structures

- Primary data structures: `struct sysinfo_1_1_1`, `struct sysinfo_1_2_1`, `struct sysinfo_1_2_2`, `struct sysinfo_1_2_2_extension`, `struct sysinfo_2_2_1`, `struct sysinfo_2_2_2`, ....
- Key macros/constants: `__ASM_S390_SYSINFO_H`, `LPAR_CHAR_DEDICATED`, `LPAR_CHAR_SHARED`, `LPAR_CHAR_LIMITED`, `TOPOLOGY_NR_MAG`.
- Callable helpers or declarations: `stsi`, `void`, `register_service_level`, `unregister_service_level`, `sthyi_fill`.
- Direct dependencies pulled into the interface: `<linux/uuid.h>`, `<asm/bitsperlong.h>`, `<asm/asm.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/uuid.h>`, `<asm/bitsperlong.h>`, `<asm/asm.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. The header also depends on the compiler accepting the embedded s390 inline-assembly constraints and on surrounding asm helper macros remaining consistent.

## Integration Points

The file is an include-time integration point for the s390 architecture port. Generic kernel code or nearby s390 subsystem code includes it to pick up arch-specific contracts without duplicating constants or structure layouts.

## Risks

Packed structs and bitfields make layout drift a primary risk; even small source edits can silently change hardware-visible or ABI-visible offsets. Inline assembly introduces register-constraint, fault-restart, and facility-detection risks that are hard to catch without architecture-specific testing.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. Assembler acceptance of the embedded instruction sequences is also a direct build-time signal for this header. The source itself is 231 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
