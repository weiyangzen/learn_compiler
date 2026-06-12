# Research: sources/linux/arch/s390/include/asm/set_memory.h

## Purpose

Declares s390 page-attribute mutation flags and helpers for changing direct-map and kernel mapping permissions.

## Important APIs/Data Structures

- Key macros/constants: `_ASMS390_SET_MEMORY_H`, `SET_MEMORY_RO`, `SET_MEMORY_RW`, `SET_MEMORY_NX`, `SET_MEMORY_X`, `SET_MEMORY_4K`, `SET_MEMORY_INV`, `SET_MEMORY_DEF`, ....
- Callable helpers or declarations: `__set_memory`, `set_direct_map_invalid_noflush`, `set_direct_map_default_noflush`, `set_direct_map_valid_noflush`, `kernel_page_present`.
- Direct dependencies pulled into the interface: `<linux/mutex.h>`.

## Control Flow

Runtime behavior is concentrated in inline helpers declared here. Those helpers read existing task/CPU state, apply arch-specific checks or transformations, and hand a compact result back to their callers; any heavier orchestration happens in the C files that include this header.

## Dependencies

It directly depends on `<linux/mutex.h>` for generic kernel types, arch register definitions, or subsystem-specific helper macros.

## Integration Points

It integrates with the memory-management and early-boot layers, shaping how generic MM and linker code specialize their behavior for s390.

## Risks

The main risk is semantic drift between these declarations and the out-of-line code that assumes exact macro values or structure shapes.

## Test/Build Signals

The primary signal is successful inclusion and compilation from the s390 arch build, because most files here are headers with inline helpers or declarative layouts instead of standalone tests. Extern declarations imply that link-time failures or missing definitions in the owning subsystem are useful secondary signals. The source itself is 68 lines long, which is a rough indicator of scope: larger headers here usually encode broad subsystem contracts rather than one-off constants.
