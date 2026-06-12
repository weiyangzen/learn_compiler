# Research: sources/linux/tools/testing/selftests/kvm/x86/fix_hypercall_test.c

## Purpose
Tests KVM's hypercall instruction patching quirk. It verifies that an initially wrong native hypercall opcode is either fixed by KVM or left to #UD depending on `KVM_X86_QUIRK_FIX_HYPERCALL_INSN`.

## Important APIs/Data Structures
Uses KVM test harness macros, `KVM_HC_SCHED_YIELD`, `KVM_CAP_DISABLE_QUIRKS2`, `KVM_X86_QUIRK_FIX_HYPERCALL_INSN`, opcode arrays for `vmcall` and `vmmcall`, and a guest #UD handler.

## Control Flow
The guest copies the non-native hypercall opcode into `hypercall_insn`, executes sched-yield, and checks either successful patching to the native opcode or a #UD-handler return of `-EFAULT`. Two harness tests run with the quirk enabled and disabled. Host setup installs the #UD handler, optionally disables the quirk, maps xAPIC, and enters the guest.

## Dependencies
Requires quirk capability support and host CPU vendor detection.

## Integration Points
Covers CPUID/KVM paravirtual hypercall plumbing, guest exception handling, APIC ID argument setup, and test harness execution.

## Risks
Assumes 3-byte hypercall opcodes and a writable inline instruction slot. Vendor detection must match KVM's expected native instruction.

## Test/Build Signals
Passes when both harness cases complete with the expected return code and opcode bytes.
