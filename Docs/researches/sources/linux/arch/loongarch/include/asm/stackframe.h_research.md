# Research: sources/linux/arch/loongarch/include/asm/stackframe.h

## Purpose
Provides the assembly macros that build, save, restore, and annotate LoongArch kernel stack frames during entry, exceptions, and returns.

## Important APIs/Data Structures
Assembly labels/macros: `cfi_rel_offset`, `cfi_st`, `cfi_restore`, `cfi_ld`, `SETUP_TWINS`, `SETUP_MODES`, `SETUP_DMWINS`, `JUMP_VIRT_ADDR`, `STACKLEAK_ERASE`, `BACKUP_T0T1`.

## Control Flow
Most control flow is inlined or macro-expanded at use sites through `cfi_rel_offset`, `cfi_st`, `cfi_restore`, `cfi_ld`, `SETUP_TWINS`, `SETUP_MODES`, `SETUP_DMWINS`, `JUMP_VIRT_ADDR`, `STACKLEAK_ERASE`, `BACKUP_T0T1`. Behavior changes materially under configuration guards such as `CONFIG_KSTACK_ERASE`, `CONFIG_SMP`, `CONFIG_KGDB`.

## Dependencies
Direct dependencies visible in this file include `linux/threads.h`, `asm/addrspace.h`, `asm/asm.h`, `asm/asmmacro.h`, `asm/asm-offsets.h`, `asm/loongarch.h`, `asm/thread_info.h`, `asm/unwind_hints.h`. Important configuration gates are `CONFIG_KSTACK_ERASE`, `CONFIG_SMP`, `CONFIG_KGDB`.

## Integration Points
It is on the most latency-sensitive kernel entry boundary and must stay synchronized with `struct pt_regs`, thread-info flags, and the generated asm offsets.

## Risks
This code is tightly ABI-coupled: register-save order, offsets, and unwind metadata must stay synchronized with C-visible layouts and tooling expectations. Configuration splits increase review risk because some paths are only compiled or exercised under subsets such as `CONFIG_KSTACK_ERASE`, `CONFIG_SMP`, `CONFIG_KGDB`.

## Test/Build Signals
There is no standalone test target here; the practical signal is whether dependent translation units compile and whether runtime behavior in the consuming subsystem remains correct.
