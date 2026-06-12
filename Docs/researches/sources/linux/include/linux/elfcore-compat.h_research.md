# Research: sources/linux/include/linux/elfcore-compat.h

## Purpose
Defines compat-mode ELF core dump structures whose layout mirrors native `elfcore.h` records while using 32-bit-compatible scalar types.

## Important APIs/Data Structures
Structures include `compat_elf_siginfo`, `compat_elf_prstatus_common`, `compat_elf_prpsinfo`, and `compat_elf_prstatus`. They use compat types for signal data, IDs, flags, timevals, general registers, and fixed-size process name/argument buffers.

## Control Flow
Compat coredump code populates these structures when dumping a 32-bit task on a 64-bit-capable kernel. If `CONFIG_ARCH_HAS_ELFCORE_COMPAT` is enabled, architecture-specific register layouts are included from `asm/elfcore-compat.h`.

## Dependencies
Includes `linux/elf.h`, `linux/elfcore.h`, and `linux/compat.h`.

## Integration Points
Integrates compat task dumping with debuggers expecting 32-bit ELF core note layouts.

## Risks
The fixed `pr_fname[16]` is UAPI-visible and cannot follow future `TASK_COMM_LEN` changes. Any mismatch with native semantics or architecture register layout can break debugger interpretation.

## Test/Build Signals
Signals include compat coredump tests, debugger inspection of NT_PRSTATUS/NT_PRPSINFO notes, and architecture builds with `CONFIG_ARCH_HAS_ELFCORE_COMPAT`.
