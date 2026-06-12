# Research: sources/linux/arch/x86/events/intel/ds.c

## Purpose
This file implements Intel Debug Store support for the x86 perf subsystem, covering BTS and multiple generations of PEBS, including adaptive PEBS and architectural PEBS. It owns buffer allocation, per-CPU DS/PEBS MSR programming, record decoding, sample construction, event constraint tables, and drain paths that convert raw hardware records into perf samples.

## Important APIs/Data Structures
- `DEFINE_PER_CPU_PAGE_ALIGNED(struct debug_store, cpu_debug_store)`: per-CPU DS control block mapped into the CPU entry area.
- PEBS data-source tables such as `pebs_data_source[]`, `lnc_pebs_data_source[]`, `pnc_pebs_l2_hit_data_source[]`, `arw_pebs_l2_hit_data_source[]`, and `omr_data_source[]`: map model-specific encodings into generic `perf_mem_data_src` values.
- `union intel_x86_pebs_dse` and `union omr_encoding`: decode model-specific latency and off-core memory response bits.
- Record layouts:
  - legacy fixed-size: `pebs_record_core`, `pebs_record_nhm`, `pebs_record_hsw`, `pebs_record_skl`
  - adaptive/architectural layouts parsed by `pebs_basic`, `arch_pebs_header`, and related group headers from shared headers.
- Buffer management helpers: `alloc_ds_buffer()`, `alloc_bts_buffer()`, `alloc_pebs_buffer()`, `reserve_ds_buffers()`, `release_ds_buffers()`.
- Drain and decode entry points:
  - `intel_pmu_drain_bts_buffer()`
  - `intel_pmu_drain_pebs_core()`
  - `intel_pmu_drain_pebs_nhm()`
  - `intel_pmu_drain_pebs_icl()`
  - `intel_pmu_drain_arch_pebs()`
- PEBS lifecycle helpers:
  - `intel_pmu_pebs_add()/del()`
  - `intel_pmu_pebs_enable()/disable()`
  - `intel_pmu_pebs_enable_all()/disable_all()`
  - `intel_pebs_constraints()`
- Init selectors:
  - `intel_ds_pebs_init()`
  - `intel_arch_pebs_init()`
  - `intel_pebs_init()`

## Control Flow
1. During PMU initialization, `intel_pebs_init()` selects either architectural PEBS (`pebs_format == 0xf`) or legacy Debug Store PEBS.
2. `intel_ds_pebs_init()` or `intel_arch_pebs_init()` configures global `x86_pmu` hooks such as record size, drain callback, enable/disable functions, and capability flags.
3. `reserve_ds_buffers()` allocates per-CPU `debug_store`, BTS buffers, and PEBS buffers, maps them into the CPU entry area, and programs `MSR_IA32_DS_AREA`. Architectural PEBS instead programs `MSR_IA32_PEBS_BASE` in `init_arch_pebs_on_cpu()`.
4. Event scheduling consults `intel_pebs_constraints()` to decide whether a precise event is supported and which flags should be set in `event->hw.flags`.
5. On event add/remove, `intel_pmu_pebs_add()` and `intel_pmu_pebs_del()` update PEBS user counts, large-PEBS counts, PT-output counts, and whether perf needs schedule callbacks.
6. On event enable, `intel_pmu_pebs_enable()` updates `cpuc->pebs_enabled`, adaptive data configuration, interrupt thresholds, auto-reload state, and optional PEBS-via-PT programming. Disable reverses this and may drain large PEBS records first.
7. On PMIs or schedule-out paths, the active drain function walks the raw PEBS/BTS buffer, associates records with events using status bits or counter masks, and emits samples through perf.
8. Record decoding flows through helpers such as `setup_pebs_fixed_sample_data()`, `setup_pebs_adaptive_sample_data()`, and `setup_arch_pebs_sample_data()`, which populate IP, time, weight, data source, transaction state, register snapshots, branch stacks, and optional counter snapshots.

## Dependencies
- Generic perf core APIs: sample preparation, overflow delivery, output buffering, lost-sample accounting, schedule callbacks.
- x86 PMU globals and helpers from `../perf_event.h`.
- MSR access, CPU entry area mapping, TLB invalidation, and instruction decoding helpers from x86 architecture headers.
- LBR integration via branch-stack save helpers and `intel_pmu_store_pebs_lbrs()`.
- Hybrid PMU support for per-core-type data-source tables and constraints.
- Optional XSAVE-style architectural PEBS metadata indirectly through shared PMU structures and headers.

## Integration Points
- Programs `MSR_IA32_DS_AREA`, `MSR_IA32_PEBS_BASE`, `MSR_IA32_PEBS_ENABLE`, `MSR_PEBS_DATA_CFG`, reload MSRs, and PEBS index MSRs depending on hardware generation.
- Couples to scheduler hooks through `intel_pmu_pebs_sched_task()` when large PEBS or context-sensitive metadata requires draining on schedule-out.
- Supplies event-constraint tables for many Intel families, feeding the broader x86 PMU event scheduler.
- Feeds perf sample output with optional branch stacks, precise memory data-source metadata, transaction metadata, and sample-read counter snapshots.
- Exposes auxiliary PMU capabilities such as `PERF_PMU_CAP_AUX_OUTPUT` and `PERF_PMU_CAP_EXTENDED_REGS` when the hardware supports them.

## Risks
- This file is highly format-sensitive. A mismatch between hardware PEBS layout and the parser can corrupt sample interpretation rather than fail cleanly.
- Buffer management crosses CPU-entry-area mappings, TLB shootdowns, per-CPU state, and offline CPU handling; bugs here can cause stale mappings or broken debug-store programming.
- Legacy PEBS collision handling in `intel_pmu_drain_pebs_nhm()` can drop ambiguous records intentionally. That is correct defensively, but it means precise-event counts may under-report in collision-heavy scenarios.
- Adaptive PEBS changes record size dynamically. The code explicitly drains the buffer before switching `MSR_PEBS_DATA_CFG`, showing that mixed-size records are unsafe.
- PEBS IP fixup for old formats depends on LBR contents and instruction decoding under NMI constraints. If decoding fails or LBR state is stale, exactness downgrades.
- Hybrid latency decoding is model-specific and spreads across several helper paths (`grt`, `cmt`, `lnc`, `pnc`, `arw`, `nvl`). A wrong PMU-type dispatch would mislabel data sources.

## Test/Build Signals
- Build signals:
  - Large families of static event-constraint tables show which events are accepted for each microarchitecture.
  - Multiple init paths keyed by `x86_pmu.intel_cap.pebs_format` indicate compile-time support for both DS PEBS and architectural PEBS.
  - Warnings such as `WARN_ON_ONCE` on malformed sizes, missing buffers, or invalid counter associations act as internal assertions.
- Runtime signals:
  - `pr_cont()` messages advertise PEBS format selection, baseline mode, and PEBS-via-PT availability during PMU init.
  - `x86_pmu.pebs_active` / `x86_pmu.bts_active` only become true after buffer reservation and MSR programming succeed.
  - Drain functions explicitly update counts even in no-record auto-reload cases, which is a key correctness signal for read/disable paths.
  - Functional validation would come from successful precise sampling, correct `PERF_SAMPLE_*` fields, accurate branch stacks, and absence of warnings about record size or buffer allocation failures.
