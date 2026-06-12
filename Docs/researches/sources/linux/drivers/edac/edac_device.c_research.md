# Research: sources/linux/drivers/edac/edac_device.c

## Purpose
This file is the core implementation of the generic `edac_device` subsystem for non-memory ECC/RAS blocks. It allocates control structures, manages global registration and polling lifecycle, updates CE/UE counters, and also provides the newer feature-oriented `edac_dev_register()` helper used for scrub/ECS/memory-repair sysfs devices.

## Important APIs/data structures
- Global `device_ctls_mutex` and `edac_device_list`: serialization and registry of all active `edac_device_ctl_info` instances.
- `edac_device_alloc_ctl_info()`: allocates the controller, instance array, block array, private storage, initializes names/counters, and registers the root kobject.
- `edac_device_add_device()` / `edac_device_del_device()`: core registration and deregistration APIs that bind the object into the global list, sysfs tree, and optional polling workqueue.
- `edac_device_workq_function()` and related setup/reset/teardown helpers: polling engine for device drivers that supply `edac_check`.
- `edac_device_handle_ce_count()` / `edac_device_handle_ue_count()`: generic counter propagation and logging/panic policy for non-memory EDAC devices.
- `edac_dev_register()`: newer synthetic-device registration path that attaches RAS feature groups such as scrub, ECS, and memory repair to the EDAC bus.

## Control flow
- Drivers first call `edac_device_alloc_ctl_info()`, which allocates instances/blocks/private data, fills names, sets default CE/UE logging policy, marks the object `OP_ALLOC`, and creates the root kobject via `edac_device_register_sysfs_main_kobj()`.
- `edac_device_add_device()` inserts the object into the global list, stamps `start_time`, creates the sysfs hierarchy, and either starts a delayed-work polling loop or marks the device interrupt-driven.
- The polling loop locks the global device mutex, skips offline devices, runs the driver’s `edac_check()` callback, and reschedules itself using the configured poll interval.
- `edac_device_del_device()` flips the object offline, removes it from the global list, tears down polling, removes sysfs, and returns the detached control structure so the caller can free it.
- Error-reporting callbacks validate instance/block indices, increment block/instance/controller counters, log to the kernel, and optionally panic on UEs.
- `edac_dev_register()` is a separate registration model: it parses a feature list, allocates per-feature state, asks feature-specific descriptor builders to populate attribute groups, registers a synthetic device on the EDAC bus, and ties cleanup to the parent device with devres.

## Dependencies
- Shared EDAC module helpers such as `edac_queue_work()`, `edac_mod_work()`, `edac_stop_work()`, and `edac_op_state_to_string()`.
- Sysfs/kobject support from `edac_device_sysfs.c`.
- Feature descriptor helpers from other EDAC files, notably scrub, ECS, and memory-repair descriptor builders.

## Integration points
- Non-memory hardware drivers such as cache or interconnect EDAC drivers use this file’s `edac_device_ctl_info` registration path.
- CXL- or RAS-feature-style drivers can use `edac_dev_register()` to publish standardized control groups without implementing the legacy instance/block hierarchy.
- Logging and panic policies are per-controller fields here, unlike the MC-wide globals used in the memory-controller path.

## Risks
- The legacy and newer feature-registration paths coexist in one file, increasing conceptual load and making partial refactors risky.
- The global list is keyed by `struct device *` and `dev_idx`, so misuse by low-level drivers can create duplicate-registration edge cases.
- Polling mode correctness depends on low-level drivers supplying sane `edac_check` callbacks and respecting object lifetime.
- Counter/logging helpers trust driver-provided instance/block indices; bad values are detected and logged, but the original event is dropped.

## Test/build signals
- Many symbols are exported, marking this file as core subsystem infrastructure rather than a leaf driver.
- Runtime evidence includes EDAC device sysfs creation, delayed-work polling for polled devices, and kernel log output on CE/UE injection.
- The feature-registration side is exercised indirectly by drivers that expose scrub/ECS/memory-repair controls on the EDAC bus.
