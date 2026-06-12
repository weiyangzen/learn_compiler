# Research: sources/linux/tools/testing/selftests/kvm/arm64/host_sve.c

## Purpose
`host_sve.c` checks that host FPSIMD/SVE/SME state survives signal handling and repeated `KVM_RUN` ioctls. It focuses on host register preservation, not guest SVE support.

## Important APIs/data structures
`guest_code()` emits ten `GUEST_UCALL_NONE()` exits and then `GUEST_DONE`. `handle_sigill()` advances the host PC past a deliberate `udf #0`. `do_sve_roundtrip()` sets predicate register `p0`, triggers SIGILL, and compares predicate population counts before and after. `test_run()` interleaves host SVE roundtrips with guest runs.

## Control flow
`main()` skips if `getauxval(AT_HWCAP)` lacks `HWCAP_SVE`. The test registers a SIGILL handler, creates a one-vCPU VM, performs a baseline SVE signal roundtrip, then loops over guest exits. Each `UCALL_NONE` causes two host SVE roundtrips before re-entering KVM; `UCALL_DONE` ends the loop.

## Dependencies
The test depends on host SVE support, signal handling, inline assembly with `.arch_extension sve`, `kvm_util.h`, and `ucall_common.h`. It uses `AT_HWCAP` from `sys/auxv.h`.

## Integration points
`Makefile.kvm` builds it as `arm64/host_sve`. It integrates with generic one-vCPU creation and ucall handling while using host-only SVE operations around `KVM_RUN`.

## Risks
Compiler/assembler support for SVE assembly is required. The SIGILL handler assumes the undefined instruction is 4 bytes and safely skippable. The test reports failure if the predicate bit count changes, but it does not inspect every SVE register lane.

## Test/build signals
A host without SVE returns `KSFT_SKIP`. A pass prints that signal roundtrips preserved predicate bits and reaches guest done.
