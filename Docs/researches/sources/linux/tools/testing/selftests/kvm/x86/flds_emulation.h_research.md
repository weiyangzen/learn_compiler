# Research: sources/linux/tools/testing/selftests/kvm/x86/flds_emulation.h

## Purpose
Provides shared helpers for tests that deliberately trigger KVM emulation failure on the unsupported `flds [eax]` instruction.

## Important APIs/Data Structures
Defines `FLDS_MEM_EAX`, inline `flds(u64 address)`, and `handle_flds_emulation_failure_exit(struct kvm_vcpu *vcpu)`. The helper validates `struct kvm_run::emulation_failure` fields including suberror, flags, instruction size, and opcode bytes.

## Control Flow
`flds()` emits the raw two-byte opcode using EAX as the memory operand. The handler expects `KVM_EXIT_INTERNAL_ERROR`, checks `KVM_INTERNAL_ERROR_EMULATION`, requires instruction bytes to be present, verifies bytes `0xd9 0x00`, then advances guest RIP by two bytes so the caller can resume execution.

## Dependencies
Depends on `kvm_util.h`, KVM's internal-error emulation ABI, and tests arranging an access that forces emulation, commonly MMIO.

## Integration Points
Used by emulation-failure selftests to centralize strict exit validation and recovery.

## Risks
If KVM begins emulating this instruction or changes the instruction-byte reporting ABI, users of this helper need updates.

## Test/Build Signals
Header-only helper; build signal is successful inclusion. Runtime signal is the caller's successful resume after the validated emulation-failure exit.
