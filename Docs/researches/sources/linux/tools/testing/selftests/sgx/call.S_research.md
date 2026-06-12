# Research: sources/linux/tools/testing/selftests/sgx/call.S

## Purpose
This assembly wrapper calls the vDSO SGX enclave entry routine while preserving callee-saved registers for the host selftest.

## Important APIs/data structures
- Exports `sgx_enter_enclave`.
- Calls the global function pointer `vdso_sgx_enter_enclave`.
- Saves and restores `r15`, `r14`, `r13`, `r12`, and `rbx`.
- Pushes stack arguments expected by the vDSO ABI before the indirect call.

## Control flow
The wrapper saves callee-saved registers, arranges the extra stack arguments for the vDSO call, calls `*vdso_sgx_enter_enclave(%rip)`, removes the temporary stack arguments, restores registers, and returns the vDSO result to C.

## Dependencies
It depends on the x86_64 calling convention, SGX vDSO ABI, and `vdso_sgx_enter_enclave` being initialized by `main.c` before use.

## Integration points
`main.h` declares `sgx_enter_enclave`, and `main.c` uses it for the unclobbered vDSO path in `ENCL_CALL`. The wrapper complements direct calls to `vdso_sgx_enter_enclave` used when tests intentionally allow register clobbering.

## Risks
Any vDSO ABI change, stack layout mismatch, or missing `vdso_sgx_enter_enclave` initialization will make enclave entry fail. Because this is handwritten assembly, unwinding and calling-convention details must remain exact.

## Test/build signals
Build signal is successful assembly into `call.o` and link into `test_sgx`. Runtime signal is passing SGX tests that use `ENCL_CALL(..., false)`, especially `unclobbered_vdso`.
