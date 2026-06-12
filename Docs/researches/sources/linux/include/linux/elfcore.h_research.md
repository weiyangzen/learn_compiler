# Research: sources/linux/include/linux/elfcore.h

## Purpose
Defines native ELF core dump process status structures and helper hooks used by ELF coredump generation.

## Important APIs/Data Structures
Structures include `elf_siginfo`, `elf_prstatus_common`, `elf_prstatus`, and `elf_prpsinfo`. Helpers include `elf_core_copy_regs()`, `elf_core_copy_task_regs()`, `elf_core_copy_task_fpregs()`, and optional extra program-header/data callbacks such as `elf_core_extra_phdrs()` and `elf_core_write_extra_data()`.

## Control Flow
Coredump code captures signal/process metadata, copies task registers either through architecture macros or direct `pt_regs` copying, captures floating-point state, and optionally writes extra architecture segments such as gate DSO data.

## Dependencies
Includes user, bug, task-stack, signal, time, ptrace, fs, and ELF headers. Architecture macros such as `ELF_CORE_COPY_REGS` and `ELF_CORE_COPY_TASK_REGS` can override defaults.

## Integration Points
Used by ELF coredump implementation and architecture-specific register/gate-vDSO dumping.

## Risks
Register layout assumptions are guarded by `BUG_ON()` only in the fallback path. Fixed process-name and argument buffer sizes are ABI-sensitive. Extra segment helpers must keep offsets and sizes consistent.

## Test/Build Signals
Signals include ELF core generation tests, debugger register inspection, floating-point register dumps, and builds with/without `CONFIG_ARCH_BINFMT_ELF_EXTRA_PHDRS`.
