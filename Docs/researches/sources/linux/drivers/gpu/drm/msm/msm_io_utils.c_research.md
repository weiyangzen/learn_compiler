# Research: sources/linux/drivers/gpu/drm/msm/msm_io_utils.c

## Purpose
This file provides shared utility helpers for clocks, MMIO mapping, timer-backed kthread work, and interconnect lookup in the MSM DRM driver.

## Important APIs/Data Structures
Public helpers include `msm_clk_bulk_get_clock()`, `msm_clk_get()`, `msm_ioremap_mdss()`, `msm_ioremap()`, `msm_ioremap_quiet()`, `msm_ioremap_size()`, `msm_hrtimer_queue_work()`, `msm_hrtimer_work_init()`, and `msm_icc_get()`. The hrtimer helpers operate on `struct msm_hrtimer_work`, which combines an hrtimer, kthread worker, and kthread work item.

## Control Flow
Clock lookup first tries modern clock names and then legacy names with a `_clk` suffix. MMIO mapping locates named or first platform memory resources and maps them with device-managed ioremap. Timer work setup initializes an hrtimer whose callback queues kthread work and does not restart. Interconnect lookup tries the child device node first, then falls back to the MDSS parent node.

## Dependencies
It depends on platform resources, Linux clk APIs, IO memory helpers, hrtimers, kthread workers, and interconnect APIs.

## Integration Points
GPU and display code use these helpers for MMIO maps, core/bus clock lookup, devfreq idle/boost timer work, and display interconnect path discovery.

## Risks
Legacy clock fallback is useful for old bindings but can hide device-tree drift. `_msm_ioremap()` returns `ERR_PTR()` values that callers must propagate correctly. `msm_icc_get()` assumes `dev->parent` is the MDSS parent for fallback interconnect lookup.

## Test/Build Signals
Signals include successful probe on device trees using either modern or legacy clock names, correct MMIO resource names, hrtimer work firing on the intended worker, and interconnect paths resolving from child or parent nodes.
