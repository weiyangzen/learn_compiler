# Research: sources/libunwind/tests/Gia64-test-readonly.c

## Purpose
Verifies that read-only IA64 registers cannot be modified through the unwind cursor API.

## Important APIs/Data Structures
`unw_getcontext()`, `unw_init_local()`, `unw_step()`, `unw_set_reg()`.

## Control Flow
A helper entered through assembly steps up two frames and attempts to write `UNW_IA64_IP` and `UNW_IA64_AR_LC`, expecting `-UNW_EREADONLYREG` for both operations.

## Dependencies
Relies on an external `test_func()` assembly helper and libunwind register APIs.

## Integration Points
Built as `Gia64-test-readonly` with `ia64-test-readonly-asm.S` in `tests/Makefile.am`. `Lia64-test-readonly.c` is the local-only variant.

## Risks
The assertions only cover two representative read-only registers, so backend regressions on other protected registers would need separate checks.

## Test/Build Signals
Direct IA64 check target in `Makefile.am`.
