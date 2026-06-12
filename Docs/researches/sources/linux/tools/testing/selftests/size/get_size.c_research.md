# Research: sources/linux/tools/testing/selftests/size/get_size.c

## Purpose
This tiny selftest reports runtime system memory use while minimizing its own memory footprint.

## Important APIs/data structures
- Provides `_start` instead of `main` because startup files are omitted.
- Uses only `syscall(SYS_sysinfo)`, `syscall(SYS_write)`, and `syscall(SYS_exit)`.
- Defines minimal output helpers `print`, `num_to_str`, `print_num`, and `print_k_value`.
- Uses `struct sysinfo` fields `totalram`, `freeram`, `bufferram`, and `mem_unit`.

## Control flow
`_start` writes TAP headers, calls `sysinfo`, reports failure directly if the syscall fails, prints one passing test, computes used memory as total minus free minus buffer, prints a YAML-style diagnostic block in kilobytes, and exits through the raw syscall path.

## Dependencies
The program depends on the sysinfo, write, and exit syscalls and a build that can link without normal startup code. It intentionally avoids printf and most libc behavior.

## Integration points
The size Makefile builds it as a static freestanding kselftest binary. Its output can be consumed by TAP/kselftest tooling while also carrying memory metrics in comments/diagnostics.

## Risks
If a syscall fails, errno may be unsafe because TLS is not initialized. The memory-use calculation intentionally ignores cache complexities and is a coarse runtime signal, not a full accounting tool.

## Test/build signals
Build signal is a static `get_size` binary. Runtime signal is `ok 1 get runtime memory use`, `1..1`, and diagnostic memory totals in kilobytes.
