# Research: sources/linux/drivers/iommu/arm/arm-smmu/arm-smmu-qcom-debug.c

## Purpose

This file adds optional Qualcomm debug support for the ARM SMMU implementation. It tracks Translation Buffer Unit (TBU) debug blocks, dumps Qualcomm implementation-defined status when TLB sync stalls, and replaces the normal context fault path with a threaded handler that can perform hardware address-translation-on-stall (ATOS/ECATS) checks for better fault diagnosis.

## Important APIs/Data Structures

- `struct qcom_tbu` records one TBU debug block: device node of the owning SMMU, stream ID range, clock/interconnect resources, MMIO base, and halt nesting state.
- `qcom_smmu_tlb_sync_debug()` is called by the Qualcomm TLB sync hook after timeout and reads secure implementation registers with `qcom_scm_io_readl()`.
- `qcom_tbu_probe()` registers a TBU from device tree properties, especially `qcom,stream-id-range`.
- `qcom_smmu_context_fault()` is the debug-aware context fault IRQ handler exported through `arm-smmu-qcom.h`.
- `qcom_iova_to_phys()` and `qcom_tbu_trigger_atos()` coordinate TBU halt, context-bank fault masking, ATOS trigger programming, and physical-address result extraction.

## Control Flow

TBU platform probing creates `struct qcom_tbu`, maps its debug registers, obtains optional clock and interconnect paths, then appends it to global `tbu_list`. On an SMMU TLB sync timeout, `qcom_smmu_tlb_sync_debug()` logs deadlock diagnostics and, if implementation offsets are available, reads TBU power, sync acknowledgement, and safe-wait counters through SCM.

On a context fault, `qcom_smmu_context_fault()` first reads generic fault registers through helpers in `arm-smmu.c`. If no TBU has been registered, it follows the normal report/clear/resume path. If TBUs exist, it performs a software table walk, reports the fault to the IOMMU core/client, and only for unhandled faults uses `qcom_smmu_verify_fault()` to compare ATOS results before and after `io_pgtable_tlb_flush_all()`. The ATOS path finds the TBU covering the faulting SID, raises interconnect bandwidth, enables its clock, halts it, disables context fault IRQ delivery, clears stale faults, serializes via `atos_lock`, retries hardware translation up to three attempts, restores `SCTLR`, resumes the TBU, and powers resources down.

## Dependencies

The file depends on generic ARM SMMU internals from `arm-smmu.h`, Qualcomm wrapper state from `arm-smmu-qcom.h`, and Linux services for SCM calls, clocks, interconnects, device tree parsing, ratelimited logging, and managed resources. It is only active when `CONFIG_ARM_SMMU_QCOM_DEBUG` enables the declarations in the header; otherwise stub functions are used.

## Integration Points

- `arm-smmu-qcom.c` installs `qcom_smmu_context_fault` in `qcom_smmu_500_impl` and `sdm845_smmu_500_impl` when debug is enabled.
- Qualcomm TBU platform devices are registered by `qcom_smmu_module_init()` in `arm-smmu-qcom.c`; their probe calls `qcom_tbu_probe()`.
- The generic ARM SMMU core provides `arm_smmu_read_context_fault_info()`, `arm_smmu_print_context_fault_info()`, register accessors, and context-bank state used here.
- Fault reporting integrates with `report_iommu_fault()` so device drivers can handle or stall faults before the debug code terminates stalled transactions.

## Risks

This code manipulates live debug hardware while handling faults, so ordering and restoration are critical. Failure to restore `SCTLR`, resume a halted TBU, or lower bandwidth/clock resources can leave devices stalled or waste power. The global `atos_lock` prevents concurrent ATOS operations, but TBU halt nesting and fault handling still rely on precise lock ordering. `qcom_iova_to_phys()` returns `ret` as a `phys_addr_t` on one early interconnect failure path, which means negative errors become nonzero physical-looking values. Device tree SID ranges must match actual hardware routing or debug lookup will fail. Since the handler may return `IRQ_NONE` for unhandled faults after logging, interrupt behavior is deliberately different from the generic handler.

## Test/Build Signals

Build coverage requires `CONFIG_ARM_SMMU_QCOM_DEBUG` plus Qualcomm ARM SMMU support. Runtime signals include successful probing of `qcom,sc7280-tbu` or `qcom,sdm845-tbu` nodes, absence of "Unable to find TBU" and "Timeout while trying to halt TBU" logs, and useful ATOS output on real IOMMU faults. TLB deadlock paths should emit rate-limited Qualcomm status only after sync timeout. There are no in-file unit tests; validation is mainly kernel build plus platform fault-injection or hardware fault logs.
