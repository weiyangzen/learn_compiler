# Research: sources/linux/drivers/iommu/arm/arm-smmu/arm-smmu-qcom.h

## Purpose

This header defines the Qualcomm extension state and function prototypes used by the ARM SMMU Qualcomm implementation and optional debug support. It is the narrow contract between `arm-smmu-qcom.c`, `arm-smmu-qcom-debug.c`, and the generic ARM SMMU types in `arm-smmu.h`.

## Important APIs/Data Structures

- `struct qcom_smmu` embeds `struct arm_smmu_device` and adds match data, bypass-quirk state, reserved bypass context-bank index, and per-context stall-enable bits.
- `enum qcom_smmu_impl_reg_offset` names Qualcomm implementation-defined register offsets used for debug status reads.
- `struct qcom_smmu_config` stores an offset table for implementation-defined registers.
- `struct qcom_smmu_match_data` maps a platform to normal and Adreno `arm_smmu_impl` instances, optional config, and optional client ACTLR match table.
- `qcom_smmu_context_fault()`, `qcom_smmu_tlb_sync_debug()`, and `qcom_tbu_probe()` are the external debug hooks, with stubs for disabled debug config.

## Control Flow

The generic ARM SMMU device is allocated first, then Qualcomm code may reallocate it into `struct qcom_smmu` while preserving the embedded `smmu` as the object returned to the generic core. Implementation callbacks use `container_of()` to recover Qualcomm state. Debug code uses the same wrapper to reach match data and implementation register offsets. When `CONFIG_ARM_SMMU_QCOM_DEBUG` is disabled, TLB sync debug is a no-op and TBU probing returns `-EINVAL`, allowing the implementation file to compile without the debug object.

## Dependencies

The header assumes `struct arm_smmu_device`, `struct arm_smmu_impl`, `struct platform_device`, and `irqreturn_t` are visible through including translation units. It is not standalone in the sense of including every prerequisite type itself; it is included after `arm-smmu.h` in the local C files.

## Integration Points

- `arm-smmu-qcom.c` defines the match-data instances and fills `struct qcom_smmu`.
- `arm-smmu-qcom-debug.c` consumes `struct qcom_smmu` and debug function declarations.
- `arm-smmu.h` declares `qcom_smmu_impl_init()`, `qcom_smmu_module_init()`, and `qcom_smmu_module_exit()`, while this header covers Qualcomm-internal details.

## Risks

Because `struct qcom_smmu` embeds the generic SMMU object at offset zero, future changes must preserve assumptions used by `devm_krealloc()` and `container_of()`. The debug stubs hide debug functionality at compile time; callers must treat `qcom_tbu_probe()` failure as expected when debug is off. `stall_enabled` is a 32-bit bitset indexed by context-bank number, so it cannot represent context banks beyond bit 31 without widening.

## Test/Build Signals

This file is validated by compiling both debug and non-debug configurations. Important build signals are clean type visibility in `arm-smmu-qcom.c` and `arm-smmu-qcom-debug.c`, no unresolved debug symbols when `CONFIG_ARM_SMMU_QCOM_DEBUG=n`, and correct ABI between the generic SMMU object and Qualcomm wrapper fields.
