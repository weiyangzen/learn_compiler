# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/cpu_ca53_cfg_regs.h

## Purpose
This auto-generated header provides MMIO offsets for the Goya `CPU_CA53_CFG` register block. It is the address map companion to the CA53 configuration masks header.

## Important APIs/Data Structures
- Core configuration and boot-vector registers such as `mmCPU_CA53_CFG_ARM_CFG`, `mmCPU_CA53_CFG_RST_ADDR_LSB_0/1`, and `mmCPU_CA53_CFG_RST_ADDR_MSB_0/1`.
- Reset, affinity, disable, and GIC setup registers such as `mmCPU_CA53_CFG_ARM_RST_CONTROL`, `mmCPU_CA53_CFG_ARM_AFFINITY`, and `mmCPU_CA53_CFG_ARM_GIC_IRQ_CFG`.
- Power, debug, and memory attribute registers including `mmCPU_CA53_CFG_ARM_PWR_MNG`, `mmCPU_CA53_CFG_ARM_DBG_MODES`, and `mmCPU_CA53_CFG_ARM_MEM_ATTR`.
- Status and PMU readback registers such as `mmCPU_CA53_CFG_ARM_PWR_STAT_0/1`, `mmCPU_CA53_CFG_ARM_DBG_STATUS`, and `mmCPU_CA53_CFG_ARM_PMU_0/1`.

## Control Flow
Consumer code typically writes boot vectors, configures execution mode and interrupt base, then toggles reset and power-management registers. After that it polls the status offsets to observe CPU readiness and debug state. The address ordering matches a bring-up sequence even though the header itself is only offsets.

## Dependencies
This file pairs directly with `cpu_ca53_cfg_masks.h`, which gives meaning to each register's fields. It also depends on whichever MMIO abstraction is responsible for translating these offsets into actual reads and writes.

## Integration Points
- Low-level CPU-cluster initialization.
- Firmware or boot-loader code that sets reset addresses for the embedded cores.
- Debug and PMU configuration paths.

## Risks
- The split LSB/MSB reset-vector registers make address programming error-prone.
- Consumers must know which registers are write-only controls versus readback status registers.
- Because these are raw offsets, accidental use against the wrong base address would corrupt another block.

## Test/Build Signals
Successful compilation of CA53 setup code is the first signal. Runtime validation should show correct reset-vector programming, predictable status transitions after reset release, and readable PMU/debug state from the documented offsets.
