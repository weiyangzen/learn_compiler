# Research: sources/linux/tools/testing/selftests/kvm/s390/sync_regs_test.c

## Purpose
This s390x selftest verifies `KVM_CAP_SYNC_REGS` behavior for synchronized register reads and writes through `struct kvm_run`. It checks valid and invalid sync masks, GPR/ACR/CR consistency, DIAG318 state, and dirty-bit clearing.

## Important APIs/data structures
`TEST_SYNC_FIELDS` combines `KVM_SYNC_GPRS`, `KVM_SYNC_ACRS`, `KVM_SYNC_CRS`, and `KVM_SYNC_DIAG318`. `INVALID_SYNC_FIELD` exercises error handling. `guest_code()` repeatedly exits by DIAG 0x501 and increments GPR11. `compare_regs()` and `compare_sregs()` compare ioctl-fetched register state with `run->s.regs`.

## Control flow
`main()` requires `KVM_CAP_SYNC_REGS`, creates one vCPU, and runs five test functions. Invalid read and write tests set bad `kvm_valid_regs` or `kvm_dirty_regs` bits and expect `KVM_RUN` to fail with `EINVAL`. The all-valid test requests sync fields, runs to a SIEIC DIAG exit, and compares synced fields against normal get-reg ioctls. The set-values test writes GPR11, ACR0, and optionally DIAG318 through sync regs, runs, and verifies values take effect. The final test clears `kvm_dirty_regs`, writes bogus local values, and verifies KVM overwrites them with actual guest state.

## Dependencies
The file depends on s390 sync-regs support, SIEIC DIAG intercept reporting, DIAG318 helper support, KVM register ioctls, and kselftest output.

## Integration points
This test validates the fast register synchronization path used around `KVM_RUN` against the slower explicit register ioctls. It also integrates DIAG318 state into the same dirty/valid mechanism when the facility is present.

## Risks
The guest uses inline DIAG rather than ucall to avoid compiler interference with R11, making the exact intercept fields part of the expected behavior. DIAG318 is conditional, so failures may depend on host facility exposure. Invalid-bit behavior is strict and should remain `EINVAL`.

## Test/build signals
The plan has five results. A pass means invalid masks fail correctly and valid masks keep `kvm_run->s.regs` consistent with explicit KVM register ioctls.
