# Research: sources/linux/tools/testing/selftests/kvm/include/timer_test.h

## Purpose
Declares shared constants, arguments, globals, and VM lifecycle helpers for KVM timer tests.

## Important APIs/data structures
Defaults for vCPU count, iterations, timer period, error margin, and migration frequency; `struct test_args`; `struct test_vcpu_shared_data`; globals `test_args`, `vcpus[]`, and `vcpu_shared_data[]`; `test_vm_create()` and `test_vm_cleanup()`.

## Control flow
A timer test configures `test_args`, creates a VM, runs vCPUs through timer stages using shared data, then cleans up.

## Dependencies
Includes `kvm_util.h`.

## Integration points
Shared by architecture timer tests, which combine this common harness with arch-specific timer headers.

## Risks
Global arrays and defaults assume bounded vCPU counts. Timer error margins can be sensitive to host scheduling and migration frequency.

## Test/build signals
Build validates shared declarations; runtime pass/fail depends on observed timer interrupt timing against `timer_err_margin_us`.
