# Research: sources/linux/arch/powerpc/platforms/pseries/cmm.c

## Purpose
This file implements Collaborative Memory Management for shared-memory logical partitions on pSeries. It lets firmware request that Linux "loan" or reclaim pages via hypervisor page-state calls, exposing the behavior as a balloon-like subsystem with sysfs controls, OOM cooperation, reboot cleanup, and memory-hotplug awareness.

## Important APIs/data structures
Core state includes `loaned_pages`, `loaned_pages_target`, `oom_freed_pages`, `hotplug_mutex`, `cmm_thread_ptr`, and `struct balloon_dev_info b_dev_info`. Hypervisor-facing helpers are `plpar_page_set_loaned()` and `plpar_page_set_active()`. The main worker functions are `cmm_alloc_pages()`, `cmm_free_pages()`, `cmm_get_mpp()`, and `cmm_thread()`. Sysfs exposes `loaned_kb`, `loaned_target_kb`, `oom_freed_kb`, and optional simulation controls.

## Control flow
`cmm_init()` checks firmware support unless simulation mode is enabled, initializes balloon state, registers OOM/reboot/memory notifiers, creates the sysfs device, and starts `cmmthread` unless disabled. The background thread sleeps for `delay` seconds, pauses around memory-hotplug activity, reads the hypervisor memory-performance parameters with `h_get_mpp()`, computes a target loan count while respecting `min_mem_mb` and prior OOM releases, then either allocates-and-loans pages or reactivates-and-frees them. OOM notifications proactively unloan pages, reboot notifications free all loaned pages, and hotplug callbacks suspend or defer ballooning around memory topology changes.

## Dependencies
The file depends on pSeries firmware features (`FW_FEATURE_CMO`), hypervisor calls through `plpar_hcall_norets()` and `h_get_mpp()`, Linux balloon support, OOM notifiers, reboot notifiers, memory hotplug notifications, and optional balloon page migration support.

## Integration points
It integrates with the generic balloon framework, Linux memory accounting, the OOM subsystem, memory hotplug infrastructure, and sysfs. Kconfig gates it behind `CONFIG_CMM`, which in turn depends on shared-memory LPAR support.

## Risks
This code changes real page state in the hypervisor, so mismatches between Linux and firmware accounting are high-impact. The polling model can lag firmware demand changes. Several flows ignore partial errors when reactivating pages, and simulation mode intentionally bypasses firmware, which is useful for testing but can diverge from real behavior. Interaction with hotplug and migration is carefully serialized but still complex enough to risk subtle races.

## Test/build signals
The module registers via `module_init(cmm_init)` and `module_exit(cmm_exit)`. Runtime signals include the `cmm` sysfs bus/device, changing `loaned_kb` values, correct response to OOM pressure, and suspension around memory hot-remove events. `CONFIG_BALLOON_MIGRATION` enables a distinct migration path that should be covered when present.
