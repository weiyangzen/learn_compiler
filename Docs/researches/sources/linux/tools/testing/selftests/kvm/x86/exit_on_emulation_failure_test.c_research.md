# Research: sources/linux/tools/testing/selftests/kvm/x86/exit_on_emulation_failure_test.c

## Purpose
Tests `KVM_CAP_EXIT_ON_EMULATION_FAILURE` by forcing KVM to attempt unsupported `flds` emulation on an MMIO address and then validating the userspace exit.

## Important APIs/Data Structures
Uses `KVM_CAP_EXIT_ON_EMULATION_FAILURE`, `KVM_EXIT_INTERNAL_ERROR`, helper `flds()` and `handle_flds_emulation_failure_exit()` from `flds_emulation.h`, and an MMIO mapping at `0x700000000`.

## Control Flow
The VM enables exit-on-emulation-failure, maps guest virtual MMIO, and runs guest code. The guest executes `flds(MMIO_GVA)`. Host-side helper verifies internal-error metadata, instruction bytes, and suberror, advances RIP past the two-byte opcode, then resumes the guest to reach `GUEST_DONE`.

## Dependencies
Depends directly on the local `flds_emulation.h` helper and KVM emulation failure reporting support.

## Integration Points
Connects MMIO-triggered instruction emulation, internal-error ABI fields, and userspace recovery by modifying RIP.

## Risks
Assumes `flds [eax]` remains unsupported by the KVM emulator and reports instruction bytes. If KVM gains support, the test intent changes.

## Test/Build Signals
Skipped without the capability. Passing requires one emulation-failure exit followed by `UCALL_DONE`.
