# Research: sources/linux/tools/testing/selftests/kvm/arm64/vgic_irq.c

## Purpose
This test validates userspace IRQ injection into an arm64 GICv3 VM. It covers edge and level interrupts, SGIs/PPIs/SPIs where supported, EOI split and non-split modes, priority preemption, invalid injections, active-state restoration, and selected two-vCPU GIC behaviors.

## Important APIs/Data Structures
- `struct test_args` carries IRQ count, EOI mode, trigger mode, irq routing capacity, irqfd support, and shared test state.
- `enum kvm_inject_cmd` models host injection mechanisms: `KVM_IRQ_LINE`, level-info device attributes, irqfd routing, ISPENDR writes, and ISACTIVER writes.
- `struct kvm_inject_args` is passed from guest to host via ucall.
- `inject_edge_fns[]`, `inject_level_fns[]`, and `set_active_fns[]` define which injection paths support SGI/PPI/SPI classes.

## Control Flow
`main()` requires VGICv3, parses optional IRQ count and mode arguments, and either runs all trigger/EOI combinations or one selected combination. `test_vgic()` creates a one-vCPU VM, maps a guest args page, sets up VGICv3, installs the mode-specific IRQ handler, then services guest injection requests. Guest code initializes the GIC, configures priorities and trigger type, executes injection, preemption, failure, and active-restore tests, then exits. Additional two-vCPU tests validate asymmetric DIR, group enable handling for G0/G1, and virtual timer PPI behavior while SPIs are pending.

## Dependencies
The file depends on `gic.h`, `gic_v3.h`, `vgic.h`, processor exception handling, eventfd support, KVM IRQ routing caps, and ucall helpers. It assumes GICv3 guest helper implementations provide pending/active/config/priority operations.

## Integration Points
Host-side integration uses `kvm_arm_irq_line()`, `KVM_DEV_ARM_VGIC_GRP_LEVEL_INFO`, IRQ routing and irqfd helpers, direct VGIC pending/active register writes, and `vgic_v3_setup()`. Guest-host interaction is driven by `GUEST_SYNC` with a guest pointer decoded by `addr_gva2hva()`.

## Risks
The file intentionally encodes several quirks: invalid level-info writes below the reserved maximum may silently succeed, irqfd only works for SPIs, and timer PPIs are excluded from userspace PPI injection. Priority and active-state assertions are sensitive to GIC helper correctness and interrupt masking order.

## Test/Build Signals
Unsupported VGICv3 skips through `TEST_REQUIRE`. Functional failures surface as guest assertions reported by `REPORT_GUEST_ASSERT()` or host `TEST_ASSERT` failures. Command-line validation enforces IRQ count as a multiple of 32 and no more than 1024.
