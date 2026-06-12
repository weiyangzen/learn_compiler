# Research: sources/linux/arch/sparc/kernel/sys32.S

## Purpose
This file contains a tiny assembly compatibility shim for 32-bit `mmap2` on SPARC64/compat paths. It rewrites the page-offset argument to match the kernel’s `sys_mmap` expectation without disturbing the return stack by using a direct jump.

## Important APIs/data structures
- Entry point: `sys32_mmap2`.
- Target syscall: `sys_mmap`.
- Argument rewrite: `sllx %o5, 12, %o5` converts the 32-bit page-offset argument into a byte offset.

## Control flow
- The stub loads the address of `sys_mmap` into `%g1`, left-shifts argument register `%o5` by 12, and `jmpl`s directly to the native syscall implementation with `%g0` as the return register, intentionally avoiding a normal call/return pairing.

## Dependencies
- SPARC syscall calling convention.
- The native `sys_mmap` symbol.
- `<asm/errno.h>` is included, though this file itself does not use errno constants directly.

## Integration points
- Part of the 32-bit compatibility syscall surface on 64-bit kernels.
- Likely referenced from generated syscall tables rather than by C code directly.

## Risks
- Semantics depend on `mmap2` always using 4 KiB units regardless of the actual SPARC page size, which is explicitly called out in related C code.
- Because it is pure ABI glue, an incorrect shift would create silent mapping offsets rather than obvious faults.

## Test/build signals
- Build signal is straightforward assembly linkage into the syscall table.
- Runtime validation is successful 32-bit compat `mmap2` behavior against large file offsets.
