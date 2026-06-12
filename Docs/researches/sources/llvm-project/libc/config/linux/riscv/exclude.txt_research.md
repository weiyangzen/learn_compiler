# Research: sources/llvm-project/libc/config/linux/riscv/exclude.txt

## Purpose
Removes RISC-V Linux entrypoints that are unsupported by the configure-time environment or RV32 target mode.

## Important APIs/data structures
Uses `CheckSymbolExists`, `HAVE_SYS_FACCESSAT2`, `LIBC_TARGET_ARCHITECTURE_IS_RISCV32`, and appends removed labels to `TARGET_LLVMLIBC_REMOVED_ENTRYPOINTS`.

## Control flow
CMake checks for `SYS_faccessat2` and removes `libc.src.unistd.faccessat` if absent. It also removes `libc.src.time.clock_settime` when building for RISC-V 32-bit.

## Dependencies
Depends on system syscall headers and the target architecture flag exported by the LLVM libc build configuration.

## Integration points
Prunes the RISC-V `entrypoints.txt` surface after initial selection.

## Risks
Configure-time syscall headers may not match runtime kernels. RV32 removal avoids unsupported time behavior but creates API differences across RISC-V variants.

## Test/build signals
Configure logs, final removed-entrypoint lists, and separate RV32/RV64 builds should show the intended exclusions.
