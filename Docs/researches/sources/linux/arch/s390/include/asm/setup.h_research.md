# Research: sources/linux/arch/s390/include/asm/setup.h

## Purpose

Collects early boot parameters, preserved memory conventions, and machine-control entry points used during s390 platform setup.

## Important APIs/Data Structures

- Primary data structures: `struct parmarea`, `struct oldmem_data`.
- Key macros/constants: `_ASM_S390_SETUP_H`, `PARMAREA`, `COMMAND_LINE_SIZE`, `LPP_MAGIC`, `LPP_PID_MASK`, `STARTUP_NORMAL_OFFSET`, `STARTUP_KDUMP_OFFSET`, `LEGACY_COMMAND_LINE_SIZE`, ....
- Callable helpers or declarations: `register_early_console`, `vmcp_cma_reserve`, `report_user_fault`, `void`, `void`, `void`.
- Direct dependencies pulled into the interface: `<linux/bits.h>`, `<uapi/asm/setup.h>`, `<linux/build_bug.h>`, `<asm/lowcore.h>`, `<asm/types.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/bits.h>`, `<uapi/asm/setup.h>`, `<linux/build_bug.h>`, `<asm/lowcore.h>`, `<asm/types.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros. Several declarations are tightly coupled to the s390 lowcore layout, so changes in lowcore field names or offsets immediately affect this interface.

## Integration Points

It integrates with the memory-management and early-boot layers, shaping how generic MM and linker code specialize their behavior for s390.

## Risks

Lowcore-coupled helpers can fail catastrophically if field offsets, atomicity assumptions, or per-CPU addressing rules change.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. The source itself is 105 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
