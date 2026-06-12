# Research: sources/linux/drivers/soc/samsung/gs101-pmu.c

## Purpose
This file describes Google Tensor GS101 PMU register accessibility for the Exynos PMU regmap and provides secure-register accessors for PMU_ALIVE writes that must be performed through EL3 firmware.

## Important APIs/data structures
`gs101_pmu_registers` and `gs101_pmu_ro_registers` define readable/writable regmap ranges using `regmap_range`. `gs101_pmu_rd_table` and `gs101_pmu_wr_table` wrap those ranges for regmap policy. `gs101_pmu_data` marks the PMU as secure and CPU-hotplug capable. Exported accessors include `tensor_sec_reg_write()`, `tensor_sec_reg_read()`, and `tensor_sec_update_bits()`.

## Control flow
The common PMU driver consumes `gs101_pmu_data` to configure register tables. Secure writes call `arm_smccc_smc()` with `TENSOR_SMC_PMU_SEC_REG` and operation codes for write or read-modify-write. `tensor_sec_update_bits()` chooses per-bit atomic set/clear writes for most PMU_ALIVE registers and falls back to firmware RMW for registers that do not support atomic addressing.

## Dependencies
The file depends on GS101 PMU register macros from Samsung PMU headers, Linux regmap access tables, ARM SMCCC firmware calls, and the raw PMU read helper for direct reads.

## Integration points
The Exynos PMU core uses the regmap tables and secure callbacks to expose GS101 PMU registers safely. Firmware must implement the Tensor SMC ABI, and downstream PMU clients rely on atomic PMU_ALIVE updates for registers shared with other masters.

## Risks
Range-table mistakes can expose reserved registers or block valid ones. Atomic set/clear addressing mutates offset bits 15:14, so unsupported registers must remain in `tensor_is_atomic()` exclusions. Firmware failures are only warned and returned to callers, so callers need error handling.

## Test/build signals
Build coverage requires ARM64 SMCCC and GS101 PMU register definitions. Runtime signals include successful PMU regmap reads, successful secure writes/RMWs without SMC warnings, CPU hotplug operation, and no shared PMU_ALIVE bit loss under concurrent firmware or coprocessor access.
