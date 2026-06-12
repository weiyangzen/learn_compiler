# Research: sources/linux/tools/testing/selftests/mm/pkey-x86.h

## Purpose
This header provides x86 and x86_64 protection-key primitives for the generic pkey tests. It exposes PKRU access, CPUID feature checks, XSAVE layout discovery, and x86 signal-context mappings.

## Important APIs/data structures
The header defines `NR_PKEYS`, `NR_RESERVED_PKEYS`, `PKEY_BITS_PER_PKEY`, `PKEY_REG_ALLOW_NONE`, `HPAGE_SIZE`, `PAGE_SIZE`, `XSTATE_PKEY`, `XSTATE_BV_OFFSET`, and signal offset/index macros. Inline helpers include `__read_pkey_reg()`, `__write_pkey_reg()`, `cpu_has_pkeys()`, `cpu_max_xsave_size()`, `pkey_bit_position()`, `pkey_reg_xstate_offset()`, `get_arch_reserved_keys()`, `expect_fault_on_read_execonly_key()`, and a subpage allocator stub.

## Control flow
Generic tests include this header through `pkey-helpers.h` on x86. PKRU reads and writes use raw `rdpkru`/`wrpkru` opcodes. `cpu_has_pkeys()` checks CPUID leaf 7 for PKU and OSPKE. `pkey_reg_xstate_offset()` uses CPUID leaf `0xd` subleaf 9 so signal and ptrace tests can locate PKRU inside XSAVE state.

## Dependencies
It depends on x86 CPUID intrinsics/macros, general register indices in `ucontext_t`, and compiler support for inline assembly and xsave builtins used by the C tests. It assumes x86 PKRU uses two permission bits per key.

## Integration points
`protection_keys.c` uses these helpers for PKRU shadow checking, signal-frame PKRU edits, ptrace XSTATE tests, execute-only read faults, and allocation-limit expectations. `pkey_sighandler_tests.c` uses the same PKRU accessors while avoiding glibc when pkey 0 is disabled.

## Risks
The XSAVE offset calculation assumes the PKRU xstate component is enabled and discoverable; otherwise signal/ptrace tests can misread state. The hard-coded `si_pkey_offset` fallback must match libc/kernel siginfo layout. `__write_pkey_reg()` asserts immediate readback equality, so any interrupting state manipulation would become an assertion failure.

## Test/build signals
Compile success requires CPUID support and x86 context macros. Runtime support is indicated by CPUID PKU/OSPKE passing, `pkey_alloc()` succeeding, PKRU read/write round trips, expected SEGV_PKUERR behavior, and ptrace-visible PKRU state changes.
