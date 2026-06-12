# Research: sources/linux/tools/include/uapi/asm-generic/unistd.h

## Purpose

`asm-generic/unistd.h` defines the generic Linux syscall number table and syscall dispatch macros for UAPI consumers.

## Important APIs and Data Structures

Important macros include `__SYSCALL`, `__SC_3264`, `__SC_COMP`, `__SC_COMP_3264`, hundreds of `__NR_*` syscall numbers, `__NR_syscalls`, and conditional aliases for 32/64-bit variants.

## Control Flow

There is no runtime flow in the header. Preprocessor conditionals use `__BITS_PER_LONG` and compatibility macros to choose 32-bit, 64-bit, or compat syscall entries and expand the `__SYSCALL` table for includers that redefine the macro.

## Dependencies

The header includes `<asm/bitsperlong.h>`.

## Integration Points

nolibc architecture syscall wrappers and `sys.h` depend on `__NR_*` values from Linux unistd headers. Tools can also reuse the table to generate syscall metadata.

## Risks

Syscall numbers are ABI. Conditional 32/64-bit aliases must match kernel entry points, and consumers redefining `__SYSCALL` depend on stable expansion ordering.

## Test and Build Signals

Signals include compiling syscall wrappers for generic architectures, direct syscall smoke tests, and generated syscall table comparisons against kernel expectations.
