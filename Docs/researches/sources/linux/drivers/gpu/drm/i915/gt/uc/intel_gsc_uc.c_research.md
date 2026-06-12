# Research: sources/linux/drivers/gpu/drm/i915/gt/uc/intel_gsc_uc.c

## Purpose
This file orchestrates the GSC microcontroller lifecycle for i915: early support detection, firmware resource allocation, worker-driven load/proxy handling, resume/load scheduling, status dumping, and cleanup.

## Important APIs/Data Structures
Public APIs include `intel_gsc_uc_init_early()`, `intel_gsc_uc_init()`, `intel_gsc_uc_fini()`, `intel_gsc_uc_flush_work()`, `intel_gsc_uc_resume()`, `intel_gsc_uc_load_start()`, and `intel_gsc_uc_load_status()`. `gsc_work()` consumes `GSC_ACTION_FW_LOAD` and `GSC_ACTION_SW_PROXY` bits stored in `intel_gsc_uc`.

## Control Flow
Early init initializes firmware metadata and creates an ordered workqueue only if a GSC engine is present. Full init loads firmware metadata, allocates a stolen-memory GGTT VMA, creates a pinned GSC context, initializes proxy support, and marks firmware loadable. Load start queues the worker, which uploads firmware, optionally authenticates HuC through GSC, services proxy setup, and transitions firmware status to running only if proxy init is confirmed.

## Dependencies
It depends on engine discovery, stolen GEM allocation, GGTT pinning/iomap, pinned engine contexts, GSC firmware upload helpers, proxy helpers, HuC auth state, runtime PM, and HECI status registers.

## Integration Points
The file connects i915 driver init/resume with `intel_gsc_fw.c`, `intel_gsc_proxy.c`, and HuC authentication. Debugfs/status code calls its load-status printer.

## Risks
GSC memory uses stolen memory to avoid suspend-time access hazards. Worker ordering is important because HuC auth and proxy requests can depend on each other. Cleanup must flush work before destroying the workqueue and proxy resources.

## Test/Build Signals
Build signal is successful linkage of GSC UC hooks. Runtime signals include firmware status transitions, HECI FWSTS dumps, successful proxy initialization, and no queued work after fini/flush.
