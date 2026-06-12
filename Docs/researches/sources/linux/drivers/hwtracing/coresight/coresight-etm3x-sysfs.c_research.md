# Research: sources/linux/drivers/hwtracing/coresight/coresight-etm3x-sysfs.c

## Purpose
This file exposes ETMv3/PTM configuration and management state through CoreSight sysfs attribute groups. It lets users inspect hardware capabilities, adjust trace modes, configure address comparators, counters, sequencer events, context ID filters, sync/timestamp behavior, and read selected hardware management registers.

## Important APIs/Data Structures
Every attribute operates on `struct etm_drvdata` from `dev_get_drvdata(dev->parent)` and usually mutates or reads `drvdata->config`, a `struct etm_config` shadow register set.

Capability attributes include `nr_addr_cmp`, `nr_cntr`, and `nr_ctxid_cmp`. Runtime/status attributes include `etmsr`, `cntr_val`, `seq_curr_state`, `traceid`, and `cpu`.

Configuration attributes include `reset`, `mode`, `trigger_event`, `enable_event`, `fifofull_level`, address comparator controls, counter controls, sequencer transition events, context ID values/masks, `sync_freq`, and `timestamp_event`.

The exported `coresight_etm_groups` contains the main ETMv3 attribute group and a `mgmt` group built from `coresight_simple_reg32()` entries.

## Control Flow
Show/store methods parse hexadecimal values with `kstrtoul()` or paired values with `sscanf()`, validate them against hardware capability counts and masks, and then update the shadow configuration.

`reset_store()` clears the config, sets default address types, applies `etm_set_default()`, releases the sysfs trace ID, and leaves future enables to program the reset state.

`mode_store()` maps high-level mode bits to ETMv3 `ETMCR` and trace-enable control fields. It validates stall and timestamp support before enabling those features, configures context ID, branch broadcast, return stack, and calls `etm_config_trace_mode()` when kernel/user exclusion is requested.

Address attributes use `addr_idx` as the selected comparator. Single, range, start, and stop attributes enforce compatible current `addr_type` values. Range filters require an even index and a paired comparator; start/stop filters update `startstop_ctrl` and `enable_ctrl1`.

Counter, sequencer, context ID, sync, and timestamp attributes update the corresponding fields. Some live reads, such as `etmsr` and `seq_curr_state`, take runtime PM, lock, unlock CoreSight access, read hardware, then relock.

## Dependencies
This file depends on `coresight-etm.h` for register constants and `struct etm_config`, on CoreSight private helpers for management register sysfs entries, on runtime PM for live register reads, and on PID namespace APIs to restrict context ID exposure.

## Integration Points
The ETMv3 core driver passes `coresight_etm_groups` to `coresight_register()`. When users enable the CoreSight source through sysfs, `coresight-etm3x-core.c` programs the hardware from the `struct etm_config` updated here.

The `traceid` attribute calls `coresight_etm_get_trace_id()` for sysfs mode so trace decode tools can discover the source trace ID.

## Risks
Several attributes rely on selected indexes (`addr_idx`, `cntr_idx`, `ctxid_idx`) and use spinlocks to keep index/value pairs coherent. Any missing lock around multi-step index dereference can expose races.

Context ID attributes are refused outside the initial PID namespace to avoid confusing or leaking kernel-visible IDs. Removing that guard would be a security and usability regression.

Live register reads require the ETM CPU and clocks to be accessible. Missing runtime PM or CoreSight unlock/lock pairing can lead to invalid reads or stuck locks.

The viewed source contains duplicated statements in a few functions, such as repeated assignment in `cntr_rld_val_show()` and repeated `return size;` in `seq_curr_state_store()`. These are not necessarily functional failures but are maintenance signals.

## Test/Build Signals
Build signals include successful export of `coresight_etm_groups` and valid `DEVICE_ATTR_*` definitions. Runtime signals include sysfs files appearing under each ETMv3 CoreSight device, valid rejection of out-of-range comparator/counter/context indexes, successful reset followed by trace enable, and readable `mgmt` registers.

