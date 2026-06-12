# Research: sources/libunwind/src/ptrace/_UPT_get_proc_name.c

## Purpose
Resolves procedure names for a traced process by delegating to the private ELF helper layer.

## Important APIs/Data Structures
Only API is `_UPT_get_proc_name(...)`. Important structure is `struct UPT_info`, which contributes the traced PID.

## Control Flow
Extracts `ui->pid` from `arg`, then dispatches to `_Uelf64_get_proc_name()` or `_Uelf32_get_proc_name()` depending on `UNW_ELF_CLASS`; unsupported classes return `-UNW_ENOINFO`.

## Dependencies
Depends on `_UPT_internal.h` and the private ELF helper copy built by `_UPT_elf.c`.

## Integration Points
Installed in `_UPT_accessors` so remote cursors and backtrace formatters can ask for symbol names.

## Risks
Risk is dependency-heavy: wrong ELF class, bad remote mappings, or stale symbol tables simply surface as missing names.

## Test/Build Signals
Build signal is ELF-class selection at compile time. Runtime signal is correct symbol names and offsets for remote 32-bit and 64-bit targets.
