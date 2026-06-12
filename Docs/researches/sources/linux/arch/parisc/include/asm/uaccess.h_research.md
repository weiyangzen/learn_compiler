# Research: sources/linux/arch/parisc/include/asm/uaccess.h

## Purpose
Implements the PA-RISC user-memory access primitives, including inline `get_user` and `put_user` paths and no-fault kernel probes.

## Important APIs/Data Structures
Key callable interfaces are `strncpy_from_user`, `lclear_user`, `strnlen_user`, `raw_copy_to_user`, `raw_copy_from_user`. Important macros/constants include `__PARISC_UACCESS_H`, `TASK_SIZE_MAX`, `put_user`, `get_user`, `LDD_USER`, `STD_USER`, `LDD_USER`, `STD_USER`, `__get_user_internal`, `__probe_user_internal`.

## Control Flow
The inline flow selects load/store width from `sizeof(*ptr)`, wraps the access in exception-table fixups, and then optionally probes the mapping privilege after successful reads. Separate 32-bit helpers synthesize 64-bit user accesses with paired word operations, while no-fault helpers reroute the same machinery to kernel-space segment registers.

## Dependencies
Direct dependencies visible in the file include `asm/page.h`, `asm/cache.h`, `asm/extable.h`, `linux/bug.h`, `linux/string.h`, `asm/pgtable.h`, `asm-generic/access_ok.h`. Those headers provide the register layouts, generic helpers, ABI types, or framework hooks that this file layers PA-RISC behavior on top of.

## Integration Points
The header integrates with other PA-RISC architecture code, especially low-level entry, MM, scheduling, and platform support files that include it to share constants or inline helpers.

## Risks
These macros execute in fault-sensitive paths and depend on correct exception-table annotations, segment-register selection, and width-specific inline assembly. Small mistakes here can turn user-copy faults into kernel corruption or unfixable exceptions.

## Test/Build Signals
The main build signal is successful inclusion by PA-RISC code and, where inline assembly is involved, successful assembly under the relevant 32-bit or 64-bit configuration. Runtime confidence comes from the subsystems that rely on these declarations.
