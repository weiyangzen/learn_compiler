# Research: sources/linux/drivers/gpu/drm/msm/msm_gpu_trace.h

## Purpose
This header declares MSM GPU tracepoints used to observe submits, retirement, frequency changes, GEM reclaim, suspend/resume, preemption, MMU preallocation cleanup, and register access.

## Important APIs/Data Structures
The file defines `TRACE_SYSTEM drm_msm_gpu` and trace events: `msm_gpu_submit`, `msm_gpu_submit_flush`, `msm_gpu_submit_retired`, `msm_gpu_freq_change`, `msm_gmu_freq_change`, `msm_gem_shrink`, `msm_gem_purge_vmaps`, `msm_gpu_suspend`, `msm_gpu_resume`, `msm_gpu_preemption_trigger`, `msm_gpu_preemption_irq`, `msm_mmu_prealloc_cleanup`, and `msm_gpu_regaccess`.

## Control Flow
As a trace header, it expands into tracepoint declarations and, when included with `CREATE_TRACE_POINTS`, definitions. Each event specifies prototype arguments, recorded fields, assignment code, and printk formatting for trace consumers.

## Dependencies
It depends on Linux tracepoint infrastructure and MSM types such as `struct msm_gem_submit` with fields for pid, ring, ident, seqno, and fence timing.

## Integration Points
`msm_gpu_tracepoints.c` instantiates these tracepoints. Other files call the trace helpers: submit paths trace enqueue/flush/retire, shrinker traces reclaimed pages, devfreq traces clock changes, MMU preallocation cleanup traces unused pages, and register helpers trace offsets.

## Risks
Tracepoint field layouts are consumed by tooling, so changes can affect diagnostics. `msm_gpu_regaccess` can be high volume because register access helpers call it for every read/write. Trace events that dereference `submit` require callers to hold a valid submit lifetime.

## Test/Build Signals
Build signals include successful trace header generation and no duplicate `CREATE_TRACE_POINTS`. Runtime signals are visible events under ftrace/perf for submit, frequency, shrinker, and MMU cleanup paths.
