# Research: sources/llvm-project/compiler-rt/lib/profile/WindowsMMap.h

## Purpose
Declares the Windows-only POSIX mmap/flock compatibility layer used by the profile runtime and provides local macro names for the exported shim functions.

## Important APIs/Data Structures
Defines POSIX-like constants for `PROT_*`, `MAP_*`, `MS_*`, `MADV_*`, and `LOCK_*`; defines `DWORD_HI`/`DWORD_LO` offset splitting; macro-renames `mmap`, `munmap`, `msync`, `madvise`, and `flock` to `__llvm_profile_*`; and declares the corresponding functions.

## Control Flow
This header has no executable flow. Under `_WIN32`, it establishes constants and prototypes; on non-Windows targets it contributes only the include guard.

## Dependencies
Depends on Windows CRT/system headers `basetsd.h`, `io.h`, and `sys/types.h` for DWORD-sized types, file descriptor conversion support, `size_t`, and `off_t`.

## Integration Points
`WindowsMMap.c` implements these declarations. Profile runtime files can use POSIX-style names while linking to compiler-rt-local Windows symbols because of the macros in this header.

## Risks
The local constants are only a subset of POSIX semantics, and `PROT_EXEC` being `0x0` makes execute intent ambiguous. Macro renaming can surprise code included after this header. Offset splitting depends on `__USE_FILE_OFFSET64`; mismatches with CRT file offset configuration could truncate mappings.

## Test/Build Signals
Windows profile runtime compilation is the primary signal. Behavioral tests should validate large-offset mappings when file-offset-64 mode is active and confirm no unintended macro leakage into unrelated translation units.

