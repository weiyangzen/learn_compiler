# Research: sources/linux/arch/arm64/include/asm/kvm_mte.h

## Purpose
Provides assembly macros for saving and restoring guest and hypervisor Memory Tagging Extension state across world switches in arm64 KVM.

## Important APIs/Data Structures
The core interfaces are the assembler macros `mte_switch_to_guest` and `mte_switch_to_hyp`, which move `RGSR_EL1` and `GCR_EL1` between guest and host CPU-context slots when MTE and guest tag access are enabled.

## Control Flow
Each macro is guarded twice: alternatives patch out the body when `ARM64_MTE` is absent, and a runtime `HCR_EL2.ATA` check skips work when the guest cannot access allocation tags. On a switch to guest, host `RGSR_EL1` and `GCR_EL1` are saved and guest copies restored; on a switch back, guest values are saved, host values restored, and an `isb` enforces visibility before continuing.

## Dependencies
Depends on assembler-only inclusion, `asm/sysreg.h`, `CONFIG_ARM64_MTE`, and the CPU-context field offsets defined elsewhere in the KVM save-area layout.

## Integration Points
Used by EL2 world-switch assembly so guest MTE control state is preserved independently from the host’s tag-generation configuration.

## Risks
State-save mistakes here can leak host tag configuration into the guest or vice versa. Because the macros are woven directly into the world-switch path, offset drift against `struct kvm_cpu_context` is especially dangerous.

## Test/Build Signals
Signals are successful MTE-enabled KVM builds and guest/host MTE behavior that remains stable across vCPU scheduling and world switches.
