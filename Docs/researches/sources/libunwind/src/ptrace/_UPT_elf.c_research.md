# Research: sources/libunwind/src/ptrace/_UPT_elf.c

## Purpose
Pulls a private copy of the shared ELF helper code into libunwind-ptrace. The goal is architectural separation: ptrace support needs ELF parsing without linking against the main libunwind ELF objects.

## Important APIs/Data Structures
There are no file-local APIs; it includes `../elfxx.c` after including `libunwind_i.h` so the right ELF-class configuration is in scope.

## Control Flow
All substantive control flow lives in the included shared ELF implementation; this file only sets up the compile-time environment for that inclusion.

## Dependencies
Depends on `libunwind_i.h` and `../elfxx.c`.

## Integration Points
Provides the ELF helper symbols used by ptrace functions such as `_UPT_find_proc_info()` and `_UPT_get_proc_name()`.

## Risks
Risk is maintenance duplication-by-inclusion: macro mismatches could make the ptrace ELF copy diverge subtly from the main one.

## Test/Build Signals
Build signal is successful compilation of the shared ELF code into libunwind-ptrace. Runtime signal is working remote proc-name and unwind-table lookup without a direct dependency on the main library.
