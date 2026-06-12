# Research: sources/linux/drivers/dma/idxd/perfmon.h

## Purpose
This header defines the lightweight interface between the IDXD core and its performance-monitor implementation. It provides PMU-to-device conversion helpers, perf event/filter enumerations, register-address macros for the perfmon table, and a macro for generating PMU format sysfs attributes.

## Important APIs/Data Structures
- `event_to_pmu()`, `event_to_idxd()`, and `pmu_to_idxd()` convert Linux perf objects back to the owning `struct idxd_pmu` or `struct idxd_device`.
- `enum dsa_perf_events` names high-level event categories exposed by the hardware: work queue, engine, address translation, opcode, and completion categories.
- `enum filter_enc` names the supported filter slots used in `config1`: work queue, traffic class, page size, transfer size, and engine.
- `PERFMON_TABLE_OFFSET()`, `PERFMON_REG_OFFSET()`, `PERFCAP_REG()`, `PERFRST_REG()`, `OVFSTATUS_REG()`, `PERFFRZ_REG()`, `FLTCFG_REG()`, `CNTRCFG_REG()`, `CNTRDATA_REG()`, `CNTRCAP_REG()`, and `EVNTCAP_REG()` compute MMIO addresses inside the perfmon table.
- Constants like `CNTRCFG_ENABLE`, `CNTRCFG_IRQ_OVERFLOW`, `COUNTER_FREEZE`, and `OVERFLOW_SIZE` encode control semantics used by `perfmon.c`.
- `DEFINE_PERFMON_FORMAT_ATTR()` generates read-only kobject attributes exposing perf event bit layouts to userspace.

## Control Flow
- There is no runtime control flow in this header, but it shapes the perfmon flow in `perfmon.c`:
- perf event callbacks use the inline conversion helpers to navigate from perf events or PMU methods back to `idxd_device`.
- MMIO programming paths rely on the register macros here to calculate counter, filter, reset, and capability addresses from the device’s `perfmon_offset`.
- PMU sysfs `format` files are generated through the macro in this header and collected by `perfmon.c`.

## Dependencies
- Includes Linux perf, PCI, DMA, cdev, waitqueue, and IDXD headers because `struct idxd_pmu` and `struct idxd_device` are defined elsewhere in the driver stack and referenced through inline helpers.
- Depends on `registers.h` for perfmon register offsets and capability-layout unions.
- Assumes the surrounding IDXD driver has populated `idxd->reg_base` and `idxd->perfmon_offset`.

## Integration Points
- Used directly by `perfmon.c` for capability probing, counter programming, and PMU sysfs format definition.
- Indirectly connected to `irq.c` because the overflow register and width constants guide `perfmon_counter_overflow()`, which is called from the misc interrupt path.
- The `config`/`config1` bit layout documented by generated format attributes is the ABI seen by userspace `perf` tooling.

## Risks
- The register macros assume a valid and initialized `perfmon_offset`; if the device state is partially initialized, callers can compute invalid MMIO addresses.
- The header mirrors hardware layout through shift constants and filter ordering. Any mismatch with actual hardware encoding would break PMU programming while still compiling cleanly.
- Because the generated format attributes are ABI-facing, changes here would affect userspace perf event encoding.

## Test/Build Signals
- Build signals are straightforward: `perfmon.c` must compile with these inline helpers and macros, and the format-attribute macro must produce valid `struct kobj_attribute` definitions.
- Runtime signals are indirect: the PMU `format` directory contents, successful counter reads/writes, and correct overflow processing all depend on these definitions being accurate.
