# Research: sources/linux/tools/testing/selftests/kvm/lib/s390/diag318_test_handler.c

## Purpose
This file provides a helper to retrieve and cache s390x DIAGNOSE 0x0318 information through a small KVM VM. It supports tests that need to verify or use diag318 userspace-handled data.

## Important APIs/data structures
The guest helper `guest_code()` executes `diag 0,0,0x318` with a known nonzero value. `diag318_handler()` creates a one-vCPU VM, runs it until the diagnose intercept, validates intercept fields, and extracts the source GPR. The public API is `get_diag318_info()`, which caches the result and handles unsupported capability cases.

## Control flow
`get_diag318_info()` first checks `KVM_CAP_S390_DIAG318`; unsupported hosts print a one-time skip-style message and return zero. Supported hosts call `diag318_handler()` once. The handler creates a VM, runs the guest, expects `KVM_EXIT_S390_SIEIC`, verifies instruction intercept and DIAG IPA, determines the operand register from IPA bits, reads the value from `run->s.regs.gprs`, asserts it is nonzero, frees the VM, and returns it.

## Dependencies
The file depends on s390 KVM exit layout, generic KVM VM creation, `vcpu_run()`, and test assertions.

## Integration points
s390 tests call `get_diag318_info()` when they need diag318 data without embedding their own temporary VM and intercept decoder.

## Risks
The helper assumes the diagnose instruction exits to userspace and that the IPA encoding identifies the source register as expected. Unsupported capability returns zero, so callers must treat zero as unavailable.

## Test/build signals
Runtime success is a validated `KVM_EXIT_S390_SIEIC` with DIAG IPA and nonzero info. Unsupported hosts print one message and return zero rather than failing.
