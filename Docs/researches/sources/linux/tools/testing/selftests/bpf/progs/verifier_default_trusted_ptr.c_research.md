# Research: sources/linux/tools/testing/selftests/bpf/progs/verifier_default_trusted_ptr.c

## Purpose
This test verifies that a kfunc returning a default trusted pointer is recognized by the verifier as trusted and can be passed to the corresponding put/release kfunc.

## Important APIs/Data Structures
The program uses `bpf_kfunc_get_default_trusted_ptr_test()` and `bpf_kfunc_put_default_trusted_ptr_test()` from the BPF test module kfunc header. It is a `SEC("syscall")` program and returns zero on success.

## Control Flow
The program calls the get kfunc, stores the returned pointer, and passes it to the put kfunc. The verifier must propagate the trusted pointer type across the local variable and accept the release call.

## Dependencies
It depends on `vmlinux.h`, tracing and helper headers, `bpf_misc.h`, and `../test_kmods/bpf_testmod_kfunc.h`. It also depends on the BPF test module exposing the kfuncs with appropriate trusted-pointer annotations.

## Integration Points
The selftest harness checks `__success` and `__retval(0)`. The file integrates with kfunc registration, verifier BTF type metadata, and reference/trust tracking.

## Risks
If test module kfunc declarations change or the verifier's trusted pointer defaults change, this simple program can fail to load. The test is narrow but guards an important kfunc contract.

## Test/Build Signals
Expected signal is successful load of the syscall program and return value zero, proving the get/put trusted pointer pair is accepted.
