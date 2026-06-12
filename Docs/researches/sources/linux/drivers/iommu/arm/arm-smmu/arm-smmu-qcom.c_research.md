# Research: sources/linux/drivers/iommu/arm/arm-smmu/arm-smmu-qcom.c

## Purpose

This file provides Qualcomm-specific implementation hooks for the generic ARM SMMU v1/v2 driver. It handles Qualcomm SMMU firmware quirks, Adreno GPU page-table features, implementation-specific ACTLR programming, SMMU-500 reset behavior, ACPI/DT matching, and optional TBU debug platform-driver registration.

## Important APIs/Data Structures

- `struct qcom_smmu`, `struct qcom_smmu_match_data`, and `struct qcom_smmu_config` are declared in `arm-smmu-qcom.h` and populated here.
- `qcom_smmu_impl_init()` is the main entry called by generic `arm_smmu_impl_init()` to wrap `struct arm_smmu_device` in Qualcomm state.
- Several `struct arm_smmu_impl` instances define callbacks for v2, SMMU-500, SDM845 SMMU-500, and Adreno variants.
- Adreno callbacks exposed through `struct adreno_smmu_priv` include TTBR1 config lookup, TTBR0 switching, fault info collection, stall control, and PRR programming.
- `qcom_smmu_write_s2cr()` implements bypass/fault firmware workarounds when normal S2CR writes are trapped or transformed incorrectly.

## Control Flow

During generic ARM SMMU probe, `qcom_smmu_impl_init()` matches ACPI platform data or device tree compatible strings. When a match requires Qualcomm handling, `qcom_smmu_create()` checks SCM availability, extends the generic allocation with `devm_krealloc()`, selects the normal or Adreno implementation, stores match data, and returns the embedded `arm_smmu_device`.

Generic probing then calls implementation callbacks. `qcom_smmu_cfg_probe()` adjusts misreported context-bank counts for known SoCs, probes whether S2CR bypass writes behave incorrectly, reserves a bypass context bank if needed, limits mapping groups when hypervisor handling is unreliable, and imports already-valid SMR/S2CR boot mappings. Domain initialization calls either `qcom_smmu_init_context()` for normal clients or `qcom_adreno_smmu_init_context()` for GPU SMMUs, which programs ACTLR values and may enable TTBR1 split pagetables for GPU SID 0. Runtime TLB sync uses `qcom_smmu_tlb_sync()` with the Qualcomm dummy write value and optional debug dump on timeout.

## Dependencies

The file depends on the generic `arm-smmu.h` implementation hook contract, Qualcomm SCM firmware availability and wait-safe calls, Adreno private SMMU callbacks from `<linux/adreno-smmu-priv.h>`, runtime PM, OF/ACPI matching, and platform-driver registration. Debug hooks depend on `CONFIG_ARM_SMMU_QCOM_DEBUG` and `arm-smmu-qcom-debug.c`.

## Integration Points

- Generic `arm-smmu.c` calls `arm_smmu_impl_init()`, which can dispatch to `qcom_smmu_impl_init()`.
- `arm_smmu_write_s2cr()`, `arm_smmu_write_context_bank()`, TLB sync, context-bank allocation, default-domain selection, and context-fault request paths all call through `struct arm_smmu_impl`.
- Adreno GPU drivers receive callbacks through `dev_get_drvdata(dev)` and use them for per-process TTBR0 switching and fault/debug controls.
- The TBU platform driver in this file calls `qcom_tbu_probe()` from the debug file and participates in runtime PM for TBU devices.

## Risks

The Qualcomm bypass quirk intentionally transforms BYPASS and FAULT S2CR requests to work around buggy firmware, so incorrect detection can either bypass isolation or fault working devices. Adreno context-bank 0 reservation assumes GPU SID 0 and can conflict if device-tree IDs are wrong. TTBR0/TTBR1 switching requires the domain to be initialized with split page-table quirks before the GPU driver toggles TTBR0. `qcom_smmu_create()` requires SCM readiness and can defer the whole SMMU probe. ACTLR settings are data-driven by compatible strings, so new SoCs or clients without entries may run but miss performance or correctness knobs.

## Test/Build Signals

Build coverage comes from ARM SMMU Qualcomm configs, optional ACPI, optional Adreno private interface, and optional `CONFIG_ARM_SMMU_QCOM_DEBUG`. Runtime signals include successful SMMU probe without SCM defer loops, expected notices about limiting mapping groups only on affected hardware, correct default identity domains for listed Qualcomm clients, working GPU per-process pagetables, and no TLB sync timeout logs. Hardware validation should exercise device attach/detach, GPU faults/stall toggling, and S2CR bypass/fault behavior.
