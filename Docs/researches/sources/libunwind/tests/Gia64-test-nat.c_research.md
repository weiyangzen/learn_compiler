# Research: sources/libunwind/tests/Gia64-test-nat.c

## Purpose
Stress-tests IA64 NaT-bit preservation across many save/restore patterns, signal delivery, register-stack engine interactions, and unwinding.

## Important APIs/Data Structures
`unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_get_reg()`, `unw_get_fpreg()`, `unw_set_reg()`, `sigaction()`, `rse_skip_regs()`, and many assembly helpers from `ia64-test-nat-asm.S`.

## Control Flow
Builds randomized chains of save/check functions, installs a `SIGSEGV` handler that extracts saved arguments from the register stack, and uses the assembly helpers to move values and NaT states through stacked, floating, branch, memory, scratch, and predicate save locations. Each checker reads back values through a cursor and reports any mismatch.

## Dependencies
Uses IA64-specific headers, `tdep-ia64/rse.h`, and the helper routines in [ia64-test-nat-asm.S](/home/sansha-2/Github/learn_compiler/sources/libunwind/tests/ia64-test-nat-asm.S).

## Integration Points
Built as `Gia64-test-nat` in `tests/Makefile.am` and linked against both generic and local libunwind libraries. `Lia64-test-nat.c` is the local-only wrapper.

## Risks
This is deeply ABI- and kernel-dependent test logic: signal frame semantics, NaT propagation, and register-stack bookkeeping all have to agree. Randomization helps coverage but can complicate triage.

## Test/Build Signals
Direct arch test target under `ARCH_IA64` in `Makefile.am`.
