# Research: sources/linux/arch/arc/include/asm/Kbuild

## Purpose
Declares generated and generic header handling for ARC `asm/` includes.

## Important APIs/Data Structures
- `syscall-y += syscall_table_32.h`: build-system assignment that contributes to object selection, flags, or target generation.
- `generic-y += extable.h`: build-system assignment that contributes to object selection, flags, or target generation.
- `generic-y += kvm_para.h`: build-system assignment that contributes to object selection, flags, or target generation.
- `generic-y += mcs_spinlock.h`: build-system assignment that contributes to object selection, flags, or target generation.

## Control Flow
The file uses Kbuild lists rather than runtime logic. `syscall-y` identifies the generated system-call table header, and the `generic-y` entries declare headers that should be satisfied by the generic implementations instead of ARC-specific copies.

## Dependencies
- Build-system dependencies are expressed directly through Kbuild variables such as `syscall-y += syscall_table_32.h`, `generic-y += extable.h`, `generic-y += kvm_para.h`, and `generic-y += mcs_spinlock.h`.

## Integration Points
It shapes what appears under generated and installed ARC `asm/` headers during a kernel build.

## Risks
- Build metadata errors can exclude required objects or apply wrong flags without any source-level compiler error pointing at the real cause.
- Configuration-conditioned assignments make regressions easy to miss unless the affected build combinations are exercised explicitly.

## Test/Build Signals
- Build manifest data is explicit in assignments such as `syscall-y += syscall_table_32.h`, `generic-y += extable.h`, `generic-y += kvm_para.h`, and `generic-y += mcs_spinlock.h`.
- No dedicated self-test lives in this file; practical validation comes from architecture builds, boot coverage, and the subsystem paths that exercise the exported interfaces.
