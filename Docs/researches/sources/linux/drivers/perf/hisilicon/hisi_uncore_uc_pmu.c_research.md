# Research: sources/linux/drivers/perf/hisilicon/hisi_uncore_uc_pmu.c

## Purpose

This file implements the HiSilicon UC, or unified cache, uncore PMU driver. It registers ACPI platform UC PMUs, exposes UC event/filter formats, handles a UC v2 counter-write erratum, and connects UC register operations to the common HiSilicon uncore PMU framework.

## Important APIs and Data Structures

- `hisi_uncore_uc_pmu_ops` is the UC-specific `struct hisi_uncore_ops` table.
- `hisi_uc_pmu_check_filter()` validates dependencies among UC filters, especially that `srcid_en` depends on `rd_req_en`, and warns when uring channel filtering is requested outside the documented event range.
- `HISI_PMU_EVENT_ATTR_EXTRACTOR(...)` creates `config1` accessors for read-request trace tag enable, uring channel, source ID, and source-ID enable.
- `hisi_uc_pmu_write_counter()` chooses normal or erratum-aware counter writes based on the UC PMU identifier.
- `hisi_uc_pmu_online` is a dynamically allocated CPU hotplug state used by all UC PMU instances.

## Control Flow

Module init allocates a dynamic multi-instance hotplug state and registers the platform driver. Probe allocates `struct hisi_pmu`, sets driver data, initializes topology/MMIO/version, requests the shared HiSilicon IRQ handler, names the PMU as `hisi_sccl%d_uc%d_%d`, adds managed cleanup actions for hotplug and perf unregister, initializes common PMU callbacks, and registers with perf.

Event start writes the event type into `HISI_UC_EVTYPE_REGn`, configures optional uring/source-ID/trace-tag filters, unmasks interrupts, and enables the counter bit in `HISI_UC_EVENT_CTRL_REG`. PMU-level enable sets `HISI_UC_EVENT_GLB_EN`. Stop clears the same fields and masks interrupts.

## Dependencies

The driver depends on ACPI platform enumeration, Linux perf core, CPU hotplug, IRQ handling, managed device cleanup, MMIO accessors, bitfield helpers, and exported HiSilicon uncore PMU symbols.

## Integration Points

ACPI ID `HISI0291` binds this platform driver. Topology properties must provide SCCL, CCL, and submodule IDs. The common HiSilicon framework supplies event lifecycle, overflow interrupt handling, CPU hotplug migration, sysfs cpumask/identifier groups, and perf callback initialization.

## Risks

UC filter registers are PMU-global, so concurrent events with different `config1` filters may conflict. The v2 erratum workaround temporarily enables global counting to write a counter when the PMU is otherwise disabled; preserving the previous global-enable state is critical for accurate counts. `hisi_uc_pmu_check_filter()` warns but does not reject uring channel filters on unsupported event IDs. Trace-tag source ID depends on request-type trace-tag setup and cleanup ordering.

## Test and Build Signals

Build signals include namespace import from `HISI_PMU`, ACPI module table generation, and dynamic CPU hotplug state use. Runtime signals are UC PMU registration, `format` fields for `rd_req_en`, `uring_channel`, `srcid`, and `srcid_en`, valid rejection of `srcid_en` without `rd_req_en`, overflow IRQ accounting, and CPU hotplug migration. Testing on UC v2 hardware should specifically cover counter reload correctness around the erratum path.
