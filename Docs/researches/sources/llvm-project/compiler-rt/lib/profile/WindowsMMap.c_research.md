# Research: sources/llvm-project/compiler-rt/lib/profile/WindowsMMap.c

## Purpose
Supplies Windows implementations of POSIX-like `mmap`, `munmap`, `msync`, `madvise`, and `flock` for the profile runtime when building on `_WIN32`.

## Important APIs/Data Structures
Exports the macro-renamed functions declared in `WindowsMMap.h`: `__llvm_profile_mmap`, `__llvm_profile_munmap`, `__llvm_profile_msync`, `__llvm_profile_madvise`, and `__llvm_profile_flock`. It maps POSIX protection/locking flags onto Win32 `CreateFileMapping`, `MapViewOfFile`, `FlushViewOfFile`, `VirtualUnlock`, `LockFileEx`, and `UnlockFile` calls.

## Control Flow
`mmap` validates protection and anonymous/file flag combinations, translates protection to `PAGE_*`, creates a mapping from either an OS file handle or `INVALID_HANDLE_VALUE`, maps a view with read/write/execute/copy access, and returns `MAP_FAILED` on errors. `msync` rejects unsupported invalidate mode and requires one of async/sync before flushing the view. `madvise` only supports `MADV_DONTNEED`. `flock` converts a CRT file descriptor to a Windows handle and dispatches shared, exclusive, nonblocking, or unlock operations through `lock`/`UnlockFile`.

## Dependencies
Depends on `_WIN32`, `WindowsMMap.h`, Win32 APIs from `windows.h`, `_get_osfhandle`, and `InstrProfiling.h` for compiler-rt visibility.

## Integration Points
Windows profile runtime code includes `WindowsMMap.h`, which macro-renames POSIX calls to these profile-local symbols to avoid clashing with user code.

## Risks
`munmap` leaks the `CreateFileMapping` handle because the handle is not retained after `MapViewOfFile`. `msync(MS_SYNC)` cannot flush file buffers for the same reason. `PROT_EXEC` is defined as zero in the header, making execute handling effectively unreachable as written. Error reporting is coarse and returns `MAP_FAILED` or `-1` without setting POSIX errno equivalents.

## Test/Build Signals
Windows compiler-rt profile runtime builds and profile file tests that use mmap-style writing are the key signals. Targeted tests should cover anonymous mappings, file mappings, `msync`, and `flock` shared/exclusive/nonblocking behavior.

