# Research: sources/linux/tools/testing/selftests/kvm/include/guest_modes.h

## Purpose
Tracks which guest address-size/page-size modes are supported and enabled for mode-parametrized KVM selftests.

## Important APIs/data structures
`struct guest_mode` records `supported` and `enabled`; global `guest_modes[NUM_VM_MODES]`; `guest_mode_append()`, `guest_modes_append_default()`, `for_each_guest_mode()`, `guest_modes_help()`, and `guest_modes_cmdline()`.

## Control flow
Initialization populates defaults or command-line-selected modes, then tests iterate enabled modes through `for_each_guest_mode()`.

## Dependencies
Includes `kvm_util.h` for `enum vm_guest_mode` and `NUM_VM_MODES`.

## Integration points
Bridges test command-line parsing with `VM_SHAPE()` and VM creation helpers in `kvm_util.h`.

## Risks
Marking an unsupported mode enabled can fail VM creation or page-table setup. Failing to append defaults leaves mode-based tests with no coverage.

## Test/build signals
Runtime help and mode parsing should match the mode enum in `kvm_util.h`; mode-specific skip/fail behavior is the primary signal.
