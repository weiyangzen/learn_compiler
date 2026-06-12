# Research: sources/llvm-project/libc/config/linux/aarch64/exclude.txt

## Purpose
Removes AArch64 Linux entrypoints when the build host lacks required syscall definitions.

## Important APIs/data structures
Uses CMake's `CheckSymbolExists`, the `HAVE_SYS_FACCESSAT2` variable, and appends `libc.src.unistd.faccessat` to `TARGET_LLVMLIBC_REMOVED_ENTRYPOINTS` when `SYS_faccessat2` is unavailable.

## Control flow
CMake checks for `SYS_faccessat2` in `sys/syscall.h`; if not found, it emits a verbose message and removes the `faccessat` entrypoint.

## Dependencies
Depends on CMake's symbol-check module and the system syscall headers visible during configuration.

## Integration points
Runs after or alongside AArch64 entrypoint selection to prune unsupported symbols from the final LLVM libc target surface.

## Risks
The check reflects configure-time headers, which may not match a deployment kernel. Removing `faccessat` prevents build failures but reduces API coverage.

## Test/build signals
Configure logs should show the verbose exclusion only on systems without `SYS_faccessat2`. Final entrypoint lists should omit `libc.src.unistd.faccessat` in that case.
