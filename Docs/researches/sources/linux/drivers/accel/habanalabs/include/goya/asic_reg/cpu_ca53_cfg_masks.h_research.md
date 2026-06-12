# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/cpu_ca53_cfg_masks.h

## Purpose
This auto-generated header defines bitfield masks and shifts for the Goya `CPU_CA53_CFG` register block. It is the field-level contract for bringing up and managing the on-device Cortex-A53 cluster.

## Important APIs/Data Structures
- Boot and execution-mode fields: `CPU_CA53_CFG_ARM_CFG_*`.
- Reset-vector fields: `CPU_CA53_CFG_RST_ADDR_LSB_*` and `CPU_CA53_CFG_RST_ADDR_MSB_*`.
- Reset sequencing fields: `CPU_CA53_CFG_ARM_RST_CONTROL_*`.
- Topology and feature fields: `ARM_AFFINITY`, `ARM_DISABLE`, and `ARM_GIC_PERIPHBASE`.
- Interrupt and power-management fields: `ARM_GIC_IRQ_CFG_*` and `ARM_PWR_MNG_*`.
- Debug and observability fields: `ARB_DBG_ROM_ADDR_*`, `ARM_DBG_MODES_*`, `ARM_DBG_STATUS_*`, and `ARM_PMU_*`.
- Status readback fields: `ARM_PWR_STAT_0_*` and `ARM_PWR_STAT_1_*`.

## Control Flow
This file supports classic register programming flow: compose field values with `SHIFT` and `MASK`, write configuration and reset registers, then poll the corresponding power/debug status fields to confirm state transitions. Read-modify-write operations are the dominant usage pattern.

## Dependencies
The masks are paired semantically with the register addresses in `cpu_ca53_cfg_regs.h`. They also depend on caller code following the CA53 block's per-bit semantics, especially where two-bit replicated per-core fields are packed into one register.

## Integration Points
- CPU boot-vector setup.
- Reset deassertion and power-state management for the embedded CPUs.
- GIC and debug enablement.
- PMU event routing and memory-attribute programming.

## Risks
- Raw masks provide no type safety; mixing fields from different registers is easy.
- Several control fields are multi-bit and per-core, so incorrect packing can partially configure only one core.
- Auto-generated values must match the hardware RTL exactly; stale headers would misprogram the CPU complex.

## Test/Build Signals
Compilation validates macro availability only. Stronger signals are successful CPU boot from programmed reset vectors, expected GIC/debug behavior, and status polling that reflects reset and power transitions correctly.
