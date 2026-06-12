# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm4x-sysfs.c

## Purpose
This file exposes ETMv4/ETE trace configuration and management state through sysfs. It lets users inspect hardware capabilities, program mode bits, event controls, address comparators, ViewInst filters, sequencers, counters, resource selectors, single-shot comparators, context ID and VMID comparators, trace IDs, timestamp source, and selected management/register ID views.

## Important APIs/Data Structures
Most attributes read or write `struct etmv4_config` through `struct etmv4_drvdata` obtained from the parent device. The raw spinlock in `drvdata->spinlock` protects indexed shadow-state updates.

Capability attributes include `nr_pe_cmp`, `nr_addr_cmp`, `nr_cntr`, `nr_ext_inp`, `numcidc`, `numvmidc`, `nrseqstate`, `nr_resource`, and `nr_ss_cmp`.

Main configuration attributes include `reset`, `mode`, `pe`, `event`, `event_instren`, `event_ts`, `syncfreq`, `cyc_threshold`, `bb_ctrl`, ViewInst exception/event controls, address comparator controls, PE start/stop, sequencer controls, counter controls, resource selectors, single-shot controls, context ID, VMID, `cpu`, and `ts_source`.

Management views are built with `coresight_etm4x_reg()` and `coresight_etm4x_reg_showfn()`. The `mgmt` group uses `coresight_etm4x_attr_reg_implemented()` to hide registers not valid for the access method or ETM/ETE variant. The `trcidr` group exposes trace ID registers.

## Control Flow
Show/store methods parse sysfs input, validate against implementation capability fields, update shadow config, and return the input size on success. `reset_store()` clears most trace programming state, restores trace-all ViewInst defaults, releases the sysfs trace ID, and resets cscfg feature state for the CoreSight device.

`mode_store()` maps `ETMv4_MODE_ALL` bits to `TRCCONFIGR`, `TRCEVENTCTL1R`, `TRCSTALLCTLR`, and `TRCVICTLR` fields, gated by hardware capability flags such as `instrp0`, `trcbb`, `trccci`, `ctxid_size`, `vmid_size`, `trccond`, `ts_size`, `retstack`, `q_support`, `atbtrig`, `lpoverride`, `stallctl`, `nooverflow`, and `trc_error`.

Address attributes use `addr_idx` to select a comparator. Range attributes require an even comparator index and compatible pair state, then call `etm4_set_mode_exclude()` to update ViewInst include/exclude bits. Start and stop attributes program `vissctlr`. Additional address attributes select instruction/data type, context type, context comparator index, and exception level mask.

Context ID and VMID attributes refuse access outside the initial PID namespace, validate comparator availability and ID width, and clear comparator value bytes when mask bits require them.

Management register reads run `etmv4_cross_read()` through `smp_call_function_single()` so registers are accessed on the owning powered CPU. Register visibility is filtered by ETM/ETE type and MMIO versus sysreg access.

## Dependencies
The file depends on ETMv4 register and config definitions from `coresight-etm4x.h`, CoreSight private sysfs helpers, CoreSight syscfg reset hooks, runtime PM, SMP calls, PID namespace checks, and bitfield helpers.

## Integration Points
`coresight-etm4x-core.c` passes `coresight_etmv4_groups` to `coresight_register()`. The core driver's enable path programs hardware from the shadow configuration updated here. The trace ID attribute integrates with `coresight_etm_get_trace_id()` so sysfs users and decoders can identify stream IDs before or after enable.

The cscfg reset hook in `reset_store()` keeps generic configuration feature state synchronized with manual sysfs reset.

## Risks
Many sysfs controls are index-based. Locking is required so a selected index is not changed while another attribute reads or updates that indexed slot.

Hardware capability gating is essential. Programming unsupported branch broadcast, timestamp, context ID, VMID, PE comparator, resource selector, single-shot, or management registers can fail silently or trap depending on the access method.

Context ID and VMID sysfs exposure is restricted to the initial PID namespace to avoid leaking host-visible identifiers into namespaces.

Management reads depend on CPU liveness and runtime PM. Cross-CPU reads must not race with removal, hotplug, or power-down paths.

The viewed file contains duplicated lines in a few methods, such as duplicated `config` declaration and repeated timestamp clearing. These are maintenance or build risks depending on exact compile context.

## Test/Build Signals
Build signals include successful creation of all `DEVICE_ATTR_*` symbols and correct linkage of `coresight_etmv4_groups`.

Runtime signals include complete sysfs group creation, hidden management attributes for unsupported ETM/ETE access paths, correct rejection of out-of-range indexes and unsupported capabilities, successful reset plus later enable, stable `trctraceid` reads, and valid behavior under CPU hotplug/runtime PM while reading management registers.

