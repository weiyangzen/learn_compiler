# Research: sources/linux/tools/testing/selftests/kvm/include/arm64/gic.h

## Purpose
This header defines the common arm64 GIC guest helper interface and shared interrupt ID/address constants used by KVM selftests.

## Important APIs/Data Structures
- `enum gic_type` currently exposes `GIC_V3` and `GIC_TYPE_MAX`.
- Base GPA/GVA constants define identity-mapped ITS, distributor, and redistributor regions.
- INTID constants classify SGIs, PPIs, SPIs, max SPI, and the spurious IAR value.
- Function prototypes cover GIC init, IRQ enable/disable, acknowledge/EOI/DIR, priority/mask, active/pending/config/group state, and LPI redistributor setup.

## Control Flow
The header has no executable control flow; it declares the contract implemented elsewhere. Macros classify INTIDs with range checks and derive GIC MMIO layout from KVM VGIC size constants.

## Dependencies
It includes `<asm/kvm.h>` for KVM VGIC size definitions and uses types such as `gpa_t`, `u32`, `u64`, `bool`, and `size_t` supplied by the selftest build environment.

## Integration Points
VGIC tests include this header to drive guest interrupt controller state while host code injects or configures interrupts. The LPI stress test uses `gic_rdist_enable_lpis()` with the ITS helper declarations from another header.

## Risks
The base address layout assumes the test harness identity maps the GIC region and that redistributors come last because they scale with vCPU count. INTID range macros are simple numeric tests and do not encode extended SPI/PPI ranges from newer GIC revisions.

## Test/Build Signals
No standalone test exists. Build failures in GIC tests would reveal mismatches between prototypes and implementations or missing KVM VGIC constants.
