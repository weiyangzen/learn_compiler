# Research: sources/linux/tools/testing/selftests/kvm/arm64/idreg-idst.c

## Purpose
`idreg-idst.c` tests that ID register store/trap behavior matches KVM’s advertised FEAT_IDST handling. It executes system-register reads that should trap when the feature is hidden and confirms undefined-instruction handling.

## Important APIs/data structures
The key macros are `__check_sr_read()` and `check_sr_read()`, which attempt system-register reads and assert that the guest undefined handler ran. `handled` records whether the exception handler observed the trap. `guest_code()` performs the ID register access sequence. `guest_sys64_handler()` and `guest_undef_handler()` adjust exception state for expected traps.

## Control flow
`main()` calls `test_guest_feat_idst()`. That creates a one-vCPU VM, installs sync handlers, runs the guest, and expects `UCALL_DONE`. The guest attempts selected system-register accesses, each check clears `handled`, executes the read, and then asserts that the trap path set `handled`.

## Dependencies
The file depends on `test_util.h`, `kvm_util.h`, and `processor.h`. It needs arm64 exception-vector setup and system-register encoding helpers.

## Integration points
`Makefile.kvm` builds it as `arm64/idreg-idst`. It is related to the register-list and ID register policy tests but focuses on in-guest trap behavior.

## Risks
The test depends on exact exception class routing for system-register accesses. If KVM changes which ID registers are hidden or exposed under IDST policy, the hard-coded guest sequence needs updating.

## Test/build signals
Pass requires all checked reads to trap as expected and the guest to reach done. An untrapped read fails with a guest assertion naming the register.
