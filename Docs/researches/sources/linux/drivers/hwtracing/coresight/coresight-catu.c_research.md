# Research: sources/linux/drivers/hwtracing/coresight/coresight-catu.c

## Purpose
This file implements the Arm CoreSight CATU helper driver. CATU translates the fixed 1 MB-aligned ETR input address window into a scatter-gather trace buffer by programming CATU page tables, and it can also operate in pass-through mode when the associated ETR buffer is not CATU-backed.

## Important APIs and Data Structures
- `struct catu_etr_buf` stores the CATU-owned `tmc_sg_table` and the CATU table DMA base (`sladdr`) attached to an `etr_buf`.
- CATU table entries are `u64` `cate_t` values with address bits plus `CATU_ENTRY_VALID`.
- `catu_get_table()`, `catu_populate_table()`, and `catu_init_sg_table()` build the CATU table hierarchy over ETR data pages.
- `etr_catu_buf_ops` implements TMC ETR buffer operations: allocate, free, sync, and get data.
- `catu_enable()` and `catu_disable()` are CoreSight helper operations registered through `struct coresight_ops_helper`.

## Control Flow
Probe allocates driver data, enables clocks, maps registers, derives a DMA mask from `CORESIGHT_DEVID`, loads platform data, clears stale claim state, and registers a CoreSight helper with subtype CATU. Module init also registers `etr_catu_buf_ops` with the TMC ETR layer.

When an ETR buffer is allocated through CATU, `catu_alloc_etr_buf()` locates the CATU helper for the TMC ETR, allocates a `tmc_sg_table`, populates circular CATU tables, and sets `etr_buf->hwaddr` to `CATU_DEFAULT_INADDR`. On helper enable, CATU waits for READY, claims the device, finds its upstream ETR sink, obtains the ETR buffer for the active mode/path, and selects translate mode only if the ETR buffer is CATU-backed. Disable clears CONTROL, disclaims the device, and waits for READY again.

## Dependencies
This file depends on the CoreSight core registration and helper APIs, TMC ETR scatter-gather buffer helpers from `coresight-tmc.h`, register access helpers from `coresight-priv.h`, AMBA/platform probe plumbing, PM runtime, clocks, DMA masks, and firmware platform data.

## Integration Points
CATU is registered as a `CORESIGHT_DEV_TYPE_HELPER` so `coresight-core.c` can enable it adjacent to trace paths. TMC ETR calls the CATU buffer operations after `tmc_etr_set_catu_ops()`. `coresight_find_input_type()` binds CATU enablement to the connected ETR sink. Sysfs exposes management register snapshots through the `mgmt` group.

## Risks
The page-table format assumes 4 KB CATU pages and a 1 MB-aligned input address; mismatched buffer sizing or page assumptions can break translation. `catu_disable()` decrements `csdev->refcnt` before checking zero, so callers must balance enables. `catu_enable_hw()` claims the device before fetching the ETR buffer; an error after claim could leave claim cleanup dependent on surrounding failure paths. DMA mask fallback to 40 bits is conservative but may hide bad device ID reporting.

## Test and Build Signals
Build coverage comes from `CONFIG_CORESIGHT_CATU` and the AMBA/platform registration path. Runtime signals include successful CATU probe, `mgmt` sysfs register reads, ETR allocation using `ETR_MODE_CATU`, translate-mode debug logging, and trace capture where ETR RRP/RWP synchronization produces valid data through `tmc_sg_table_get_data()`.
