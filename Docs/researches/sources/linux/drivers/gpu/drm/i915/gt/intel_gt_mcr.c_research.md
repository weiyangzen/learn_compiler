# Research: sources/linux/drivers/gpu/drm/i915/gt/intel_gt_mcr.c

## Purpose
This file implements multicast/replicated register support for GT registers that require explicit steering to a group/instance. It handles platform steering tables, valid instance selection, software and hardware steering locks, reads/writes, multicast updates, reporting, and wait helpers.

## Important APIs/data structures
Exports include `intel_gt_mcr_init`, lock/unlock/sanitize helpers, `intel_gt_mcr_read`, `intel_gt_mcr_read_any_fw`, `intel_gt_mcr_read_any`, unicast and multicast writes, `intel_gt_mcr_multicast_rmw`, steering lookup/reporting helpers, subslice steering conversion, and `intel_gt_mcr_wait_for_reg`. Key data are `gt->steering_table[]`, `gt->info.l3bank_mask`, `gt->info.mslice_mask`, `gt->default_steering`, and `gt->mcr_lock`.

## Control flow
Initialization sets steering tables by platform and discovers valid L3/mslice masks. MCR access acquires the MCR lock, may acquire MTL hardware semaphore plus forcewake, programs selector fields, performs read/write through uncore, and restores selector state or multicast mode. Read-any paths identify whether the register offset falls in a steering table, choose a non-terminated target, and either steer or fall back to plain uncore read. Reporting walks steering types and optionally prints ranges.

## Dependencies
It depends on `intel_gt.h`, `intel_gt_mcr.h`, `intel_gt_print.h`, `intel_gt_regs.h`, i915 platform helpers, and wait utilities.

## Integration points
GT MMIO init initializes MCR state. Fault handling, workarounds, debugfs steering output, and register waits use these helpers for replicated registers.

## Risks
Lock ordering is explicit: MCR lock before uncore lock, and uncore lock must not be held when acquiring MCR lock. MTL hardware semaphore timeout taints CI. Steering tables must match hardware ranges; wrong tables can read terminated zero values or write the wrong instance.

## Test/build signals
Build coverage validates register symbols and enum sizes. Runtime signals include correct debugfs steering output, no semaphore timeout errors, successful MCR register reads on fused configurations, and reliable wait-for-register behavior.
