# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/cpu_if_regs.h

## Purpose
This auto-generated header defines the Goya `CPU_IF` MMIO register offsets for the CPU-facing AXI/interface block. It exposes knobs for transaction attributes, outstanding limits, and response behavior on the CPU path.

## Important APIs/Data Structures
- Queue/progress register: `mmCPU_IF_PF_PQ_PI`.
- Read/write user-attribute overrides: `mmCPU_IF_ARUSER_OVR`, `mmCPU_IF_ARUSER_OVR_EN`, `mmCPU_IF_AWUSER_OVR`, `mmCPU_IF_AWUSER_OVR_EN`.
- Transaction behavior overrides: `mmCPU_IF_AXCACHE_OVR`, `mmCPU_IF_LOCK_OVR`, `mmCPU_IF_PROT_OVR`.
- Throughput and response controls: `mmCPU_IF_MAX_OUTSTANDING`, `mmCPU_IF_EARLY_BRESP_EN`, `mmCPU_IF_FORCE_RSP_OK`.
- Addressing and fault visibility: `mmCPU_IF_CPU_MSB_ADDR`, `mmCPU_IF_AXI_SPLIT_INTR`.

## Control Flow
The header itself is declarative, but intended usage is straightforward: configure AXI attribute overrides and outstanding depth before significant CPU traffic, optionally enable or disable response shortcuts, then monitor progress or split-interrupt state. The register set shapes interface behavior rather than a one-shot operation.

## Dependencies
This header stands alone as offsets, but it depends on external code knowing the field definitions for each register and the semantics of the CPU interface block.

## Integration Points
- CPU MMIO/AXI bridge bring-up.
- Performance tuning around outstanding request depth.
- Debugging of split transactions or unusual response behavior.

## Risks
- `FORCE_RSP_OK` and related overrides can hide genuine bus errors if used carelessly.
- Attribute overrides affect system-wide ordering, caching, and protection behavior for this path.
- There are no field masks here, so callers need another source of bit semantics.

## Test/Build Signals
Build-time assurance is limited to symbol resolution. Runtime confidence comes from stable CPU-initiated memory traffic, expected outstanding-depth behavior, and absence of unexplained AXI split interrupts after configuration changes.
