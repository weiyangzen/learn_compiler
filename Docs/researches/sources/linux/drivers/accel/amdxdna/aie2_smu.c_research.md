# Research: sources/linux/drivers/accel/amdxdna/aie2_smu.c

## Purpose
- Implements the SMU command path for power on or off and dynamic performance management on AIE2 devices, with separate policies for NPU1 and NPU4-class hardware.

## Important APIs/Data Structures
- Core executor: `aie2_smu_exec()`.
- Public lifecycle hooks: `aie2_smu_init()`, `aie2_smu_fini()`.
- Per-family DPM implementations: `npu1_set_dpm()` and `npu4_set_dpm()`.
- Consumes `struct amdxdna_dev_hdl` clock tables and updates `npuclk_freq`, `hclk_freq`, `max_tops`, and `curr_tops`.

## Control Flow
- `aie2_smu_exec()` writes command and argument registers, pulses the interrupt register, polls the response register, optionally reads an output register, and rejects any response other than `SMU_RESULT_OK`.
- `npu1_set_dpm()` programs MP-NPU and H clocks individually and derives current throughput from the returned frequencies.
- `npu4_set_dpm()` programs hard and soft DPM levels, then derives throughput directly from the static clock table and total column count.
- `aie2_smu_init()` forces an off then on cycle as a health check; `aie2_smu_fini()` drops to DPM level 0 and powers the unit off.

## Dependencies
- Depends on SMU register macros and clock tables from `aie2_pci.h`.
- Used by `aie2_pm.c` and `aie2_pci.c` through `ndev->priv->hw_ops.set_dpm`.

## Integration Points
- This file is the low-level clock and power actuator under AIE2 PM policy.
- The per-device register-table files choose which DPM function backs a given NPU generation.

## Risks
- The executor assumes the SMU response register becomes nonzero for completion; if firmware semantics change, polling can mis-detect success or timeout.
- Throughput accounting differs across generations, so adding new hardware variants requires careful consistency with solver and telemetry expectations.

## Test/Build Signals
- Build signals: successful linkage against SMU register access macros and device-private clock tables.
- Runtime signals: power-on success during bring-up, valid clock metadata after mode changes, and correct throughput fields in resource-info queries.
