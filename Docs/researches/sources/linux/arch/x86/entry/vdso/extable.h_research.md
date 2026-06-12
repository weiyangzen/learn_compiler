# Research: sources/linux/arch/x86/entry/vdso/extable.h

## Purpose
Defines the macros that emit x86 vDSO-specific exception-table entries in assembly or inline assembly.

## Important APIs/Data Structures
The key macro is `_ASM_VDSO_EXTABLE_HANDLE(from, to)`, implemented either via the assembler macro `ASM_VDSO_EXTABLE_HANDLE` or as an inline-assembly string. Each entry stores two 32-bit offsets relative to `__ex_table`: the faulting instruction and its fixup target.

## Control Flow
There is no runtime control flow. The header only emits data into the `__ex_table` section during compilation so that `extable.c` can interpret it later.

## Dependencies
Depends on the vDSO linker scripts preserving `__ex_table` in the debug image and on runtime code understanding that offsets are relative to the table base rather than to each entry. It is consumed by assembly sources like `vdso64/vsgx.S`.

## Integration Points
This header is the build-time producer for the metadata consumed by `fixup_vdso_exception()`. It creates a special x86 vDSO-specific convention distinct from normal kernel exception tables.

## Risks
The relative-offset convention is easy to misuse because it differs from ordinary kernel extable handling. Any caller that emits wrong labels or assumes another encoding will produce unrecoverable runtime fixups.

## Test/Build Signals
Build signals are successful assembly of `__ex_table` sections in vDSO sources. Runtime confirmation comes indirectly from `fixup_vdso_exception()` finding matching offsets and redirecting faults correctly.
