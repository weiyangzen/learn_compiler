# Research: sources/linux/tools/testing/selftests/kvm/include/s390/debug_print.h

## Purpose
Provides s390x debugging print helpers for KVM selftests, especially SIE run-state inspection.

## Important APIs/data structures
`print_hex_bytes()`, `print_hex()`, `print_psw()`, `print_run()`, and `print_regs()` format memory, PSWs, SIE block state, and synced registers through `pr_debug`.

## Control flow
Tests call these helpers around failures or debug paths; output appears only when DEBUG enables `pr_debug`.

## Dependencies
Includes `asm/ptrace.h`, `kvm_util.h`, and `sie.h`.

## Integration points
Uses `exit_reason_str()` from common KVM utilities and `struct kvm_s390_sie_block` from the local SIE copy.

## Risks
Helpers cast numeric addresses to pointers and dereference raw memory; callers must pass valid mapped host addresses. Output is intentionally debug-only.

## Test/build signals
Compile validates s390 register constants; debug builds provide formatted dumps for diagnosing SIE exits.
