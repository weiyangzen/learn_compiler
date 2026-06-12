# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt.c

## Purpose
This is the central GT lifecycle implementation for i915. It allocates and initializes GT objects, assigns GGTT/local memory, initializes MMIO-visible hardware state, handles resume/suspend/remove/release sequencing, clears GT faults, manages scratch/kernel VM setup, records default engine context state, and exposes helper decisions such as coherent CPU map type and GT workarounds.

## Important APIs/data structures
Key exports include `intel_gt_common_init_early`, `intel_root_gt_init_early`, `intel_gt_assign_ggtt`, `intel_gt_init_mmio`, `intel_gt_init_hw`, `intel_gt_init`, `intel_gt_driver_register`, `intel_gt_driver_unregister`, `intel_gt_driver_remove`, `intel_gt_driver_release`, `intel_gt_probe_all`, `intel_gt_tiles_init`, `intel_gt_wait_for_idle`, fault helpers, and bind-context readiness helpers. The file operates mainly on `struct intel_gt`, its `info`, `uc`, `rps`, `llc`, `migrate`, `buffer_pool`, `scratch`, `vm`, and engine arrays.

## Control flow
Probe starts with root GT allocation, common early initialization, tile setup, optional extra GT/media GT setup, local-memory probing, then MMIO init. Full init applies workarounds, forcewake, scratch allocation, PM setup, kernel VM creation, engines, uc init, resume, hwconfig retrieval, default context recording, workaround verification, uc late init, and migrate init. Error paths unwind in reverse and mark wedged-on-init. Removal unregisters user interfaces, wedges/cancels work, suspends, removes uc/migrate/engines, flushes the buffer pool, and releases VM/PM/scratch/hwconfig.

## Dependencies
It depends on the listed GT headers for types, buffer pool, PM, requests, MCR, clock utilities, debugfs/sysfs, registers, and print macros. It also calls broader i915 subsystems through included headers: engines, uncore, GGTT/PPGTT, uc, RPS/RC6/LLC, renderstate, MOCS, migrate, TLB, and local memory.

## Integration points
This file is the integration point between PCI/device probe, GT tiles/media GT discovery, engine initialization, power management, user-visible debugfs/sysfs registration, fault handling, and reset/wedge policy. `intel_gt_driver_register()` attaches GT debugfs and sysfs; `intel_gt_wait_for_idle()` is used by PM and init validation.

## Risks
Ordering is critical: forcewake must wrap MMIO init, uc hardware init must wait for firmware readiness, and error unwind must avoid double-freeing VM/scratch paths. Media GT special cases must avoid replicated ring-fault operations where registers are not replicated. Scratch allocation has multiple fallbacks and a Meteor Lake workaround branch.

## Test/build signals
Build coverage should catch missing prototypes and register constants. Runtime signals include successful GT probe/resume, absence of wedge-on-init, debugfs/sysfs creation, no stuck EIR/fault reports, and idle waits completing without `-ETIME`. Debug GEM builds additionally verify engine workarounds after context load.
