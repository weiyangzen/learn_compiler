# Research: sources/linux/arch/x86/include/asm/irq_remapping.h

## Purpose
Declares the x86 IRQ-remapping capability enum, PI-data structures, and the lifecycle API for preparing, enabling, disabling, and fault-handling interrupt remapping.

## Important APIs/Data Structures
- Exported or inline routines: `irq_remapping_cap`, `set_irq_remapping_broken`, `irq_remapping_prepare`, `irq_remapping_enable`, `irq_remapping_disable`, `irq_remapping_reenable`, `irq_remap_enable_fault_handling`, `panic_if_irq_remap`, `intel_ack_posted_msi_irq`
- Key data structures: structs `msi_msg`, `irq_alloc_info`, `amd_iommu_pi_data`, `intel_iommu_pi_data`; enums `irq_remap_cap`, `<anonymous>`.
- Important macros/constants: `__X86_IRQ_REMAPPING_H`, `intel_ack_posted_msi_irq`

## Control Flow
Boot code probes capabilities, prepares and enables remapping, optionally enables fault reporting, and later uses architecture-specific posted-interrupt helpers when present; unsupported builds compile mostly to stubs.

## Dependencies
- Direct includes: `<asm/irqdomain.h>`, `<asm/hw_irq.h>`, `<asm/io_apic.h>`.
- Build signal from the file itself: approximately 98 lines of declarations/macros, which indicates this header is a non-trivial architecture contract.

## Integration Points
Bridges Intel/AMD interrupt-remapping hardware, posted interrupts, IO-APIC/MSI setup, and irqdomain allocation logic.

## Risks
IRQ remapping is security- and correctness-critical because it mediates device-originated interrupts. Wrong capability checks or PI wiring can break isolation or interrupt delivery.

## Test/Build Signals
- Compile-time signal: this header must type-check against its direct includes and any configuration-guarded stubs or declarations it exposes.
- Runtime signal: correctness is inferred from the subsystems that include it, because the header itself mostly defines interfaces, constants, inline helpers, or data layout rather than standalone execution.
