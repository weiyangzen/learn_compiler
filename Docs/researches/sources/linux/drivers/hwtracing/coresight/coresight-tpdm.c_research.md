# Research: sources/linux/drivers/hwtracing/coresight/coresight-tpdm.c

## Purpose
This file implements the Qualcomm Trace, Profiling and Diagnostics Monitor (TPDM) as a CoreSight source. It discovers supported TPDM datasets, stores user-programmed dataset configuration, applies that configuration to hardware on enable, and exposes a broad sysfs interface for DSB, CMB, and MCMB controls.

## Important APIs/Data Structures
The main state is `struct tpdm_drvdata` from `coresight-tpdm.h`, with optional `struct dsb_dataset` and `struct cmb_dataset` blocks. Dataset detection uses `tpdm_datasets_setup()` for dynamic MMIO TPDMs and `static_tpdm_datasets_setup()` for static fwnode-described TPDMs. Core operations are `tpdm_enable()`, `tpdm_disable()`, `tpdm_enable_dsb()`, `tpdm_enable_cmb()`, and the generated sysfs show/store handlers for pattern, trigger, MSR, timestamp, mode, and MCMB lane controls.

## Control Flow
Probe maps MMIO for dynamic TPDMs, reads `CORESIGHT_PERIPHIDR0` to determine dataset presence, allocates dataset state, reads optional MSR counts from device tree, and registers a CoreSight source. Static TPDM probe skips MMIO and exposes only trace ID state for topology metadata. Sysfs writes update saved dataset state under the spinlock. On enable, the driver takes a CoreSight mode, skips MMIO programming for static TPDMs, writes DSB edge controls, masks, pattern registers, trigger registers, timestamp controls, MSRs, mode bits, and enable bit, then similarly programs CMB/MCMB state. Disable clears enabled bits for present datasets and returns the CoreSight mode to disabled.

## Dependencies
The driver depends on AMBA and platform drivers, CoreSight source registration, CoreSight PMU/perf path metadata for `path->trace_id`, MMIO register access, fwnode/device tree properties, and the TPDM register/data definitions in `coresight-tpdm.h`.

## Integration Points
TPDM integrates upstream of TPDA in the CoreSight graph. TPDA inspects TPDM state and fwnode element-size properties when enabling an aggregator port. Perf/CoreSight path setup supplies the trace ID, which is exposed through a read-only `traceid` attribute after enable. Dynamic and static TPDMs are registered through `coresight_init_driver()` using separate AMBA and platform drivers.

## Risks
The sysfs surface is large and index-sensitive; incorrect visibility, MSR counts, or bounds checks can expose invalid registers or hide supported ones. Static TPDMs have no MMIO base, so helper paths must keep using `coresight_is_static_tpdm()` before hardware access. Dataset support is inferred from PIDR bits for dynamic TPDMs and fwnode properties for static TPDMs; mismatched firmware data can make TPDA unable to discover element sizes. Enable returns `-EBUSY` if already active or if CoreSight mode cannot be taken.

## Test/Build Signals
Build signals include compilation with CoreSight source support, AMBA, OF, and platform static TPDM support. Runtime signals include dataset-specific sysfs groups appearing only when supported, successful reset and integration-test sysfs behavior, trace ID visibility after enable, correct DSB/CMB register programming on hardware, and proper registration of both `coresight-tpdm` and `coresight-static-tpdm` drivers.
