# Research: sources/linux/tools/testing/selftests/kvm/arm64/vgic_v5.c

## Purpose
This selftest probes KVM GICv5 support and validates userspace-driven PPI delivery for the architectural software PPI using GICv5 system instructions.

## Important APIs/Data Structures
- `struct vm_gic` groups VM, VGIC fd, and device type.
- `GUEST_CMD_*` constants identify guest ucall phases: ready, awake, acknowledged CDIA, and deactivated/EOI.
- `gicv5_cpu_enable_interrupts()`, `gicr_insn(CDIA)`, `gic_insn(CDDI)`, and `gic_insn(CDEOI)` come from `arm64/gic_v5.h`.
- `KVM_DEV_ARM_VGIC_USERSPACE_PPIS` reports PPIs userspace may drive.

## Control Flow
`main()` disables the default VGIC, computes IPA size, probes `KVM_DEV_TYPE_ARM_VGIC_V5`, and skips if unavailable. `test_vgic_v5_ppis()` creates one VM/vCPU, installs an IRQ handler, initializes the GICv5 device, reads userspace-drivable PPIs, and asserts SW_PPI is available. The guest enables interrupts, enables PPI 3, requests injection, handles two interrupts by reading CDIA, issuing ACK and deactivation/EOI instructions, and then exits. The host toggles the PPI level high when the guest is ready and low after the guest reports deactivation/EOI.

## Dependencies
The file depends on GICv5 system instruction definitions, VGIC KVM device helpers, arm64 processor exception setup, and ucall handling.

## Integration Points
The key KVM integrations are device probing/creation for `KVM_DEV_TYPE_ARM_VGIC_V5`, `KVM_DEV_ARM_VGIC_CTRL_INIT`, `KVM_DEV_ARM_VGIC_USERSPACE_PPIS`, and `_kvm_irq_line()` with a PPI-typed IRQ number.

## Risks
GICv5 support is optional and likely platform/kernel dependent. The guest IRQ handler assumes pending interrupts cause WFI to be skipped and that CDIA validity accurately reflects the delivered interrupt. The file stores `max_phys_size` but does not use it in current control flow.

## Test/Build Signals
No GICv5 support exits `KSFT_SKIP`. Passing requires the SW_PPI bit in `KVM_DEV_ARM_VGIC_USERSPACE_PPIS`, two successful guest interrupt cycles, and no `TEST_ASSERT` failure from `run_vcpu()`.
