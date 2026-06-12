# Research: sources/linux/arch/x86/events/intel/core.c

## Purpose

This file is the main Intel x86 PMU backend for Linux perf on Core-family and later CPUs. It translates generic perf events into Intel-specific encodings, applies model-specific counter constraints and errata workarounds, manages PMU runtime state on each CPU, handles PMU interrupts, exposes PMU event/format sysfs metadata, and selects per-model or per-hybrid-PMU behavior during initialization (`intel_perfmon_event_map` at line 33, `intel_pmu_handle_irq()` at line 3689, `intel_pmu_init()` at line 7558).

## Important APIs and Data Structures

- `intel_perfmon_event_map` maps generic `PERF_COUNT_HW_*` events to Intel architectural encodings, including pseudo-encodings such as reference cycles (`0x0300`) before later fixups adjust availability or model-specific alternatives (line 33).
- The many `intel_*_event_constraints[]` tables define which counters may host a given event, including fixed-counter-only events, exclusive events, and topdown slots/metric counters. These tables are the basis for scheduling and validation (`intel_core_event_constraints` line 45 through later model tables such as `intel_glc_event_constraints` line 356 and `intel_bdw_event_constraints` line 609).
- `intel_*_extra_regs[]` tables describe additional MSRs needed for events such as offcore response filters, PEBS frontend controls, snoop response filters, and OMRs (`intel_nehalem_extra_regs` line 90, `intel_glc_extra_regs` line 346, `intel_arw_extra_regs` line 2423).
- Runtime entry points for perf are the `x86_pmu` callbacks installed by `core_pmu` and `intel_pmu`, notably `hw_config`, `enable`, `disable`, `read`, `set_period`, `update`, `handle_irq`, and CPU lifecycle hooks (`core_pmu` around line 6310, `intel_pmu` around line 6353).
- Per-CPU state is carried through `struct cpu_hw_events`, especially `active_mask`, `events[]`, `fixed_ctrl_val`, `intel_ctrl_guest_mask`, `intel_ctrl_host_mask`, `cfg_c_val[]`, `shared_regs`, `excl_cntrs`, PEBS state, and LBR state. This file allocates and populates that state in `intel_cpuc_prepare()` and `intel_pmu_cpu_starting()` (lines 5632 and 6095).
- Shared extra-register coordination uses `struct intel_shared_regs` and `struct er_account`, accessed through `intel_shared_regs_constraints()` and helpers to serialize ownership of offcore/LBR-related shared MSRs across sibling threads or PMU users (lines 3928, 3986, 5599).
- Exclusive counter handling for HT errata uses `struct intel_excl_cntrs` and dynamic constraints managed by `intel_start_scheduling()`, `intel_commit_scheduling()`, `intel_stop_scheduling()`, and `intel_get_excl_constraints()` (lines 4030, 4060, 4086, 4113).
- Static calls are used to swap in optional fast paths without repeated branching, especially for topdown period/update logic and architectural PEBS/ACR helpers (`DEFINE_STATIC_CALL*` at lines 2813, 2906, 3060, 3195, 3289).

## Control Flow

### Initialization and model selection

`intel_pmu_init()` is the top-level initializer. It reads CPUID leaf `0xA`, selects either the legacy `core_pmu` or full `intel_pmu` callback table by PMU version, initializes masks and capabilities, then switches on CPU model to install model-specific constraint tables, PEBS aliases, extra registers, limit-period functions, topdown support, TSX/TFA handling, and hybrid-PMU layouts (line 7558). The same function also:

- populates sysfs attribute-group selections for events, formats, TSX, topdown, and hybrid PMUs;
- checks counter masks and event constraints for consistency;
- probes whether LBR and extra MSRs are safely accessible under virtualization;
- enables architectural PEBS extension callbacks when supported;
- adjusts MSR ranges for full-width counters and PerfMon v6 aliasing.

For hybrid systems, `intel_pmu_init_hybrid()` allocates per-type PMU descriptors, and `init_hybrid_pmu()` binds each CPU to the correct hybrid PMU instance when the CPU comes online (lines 7420 and 6060).

### Event configuration path

The main event validation/configuration path is `intel_pmu_hw_config()` (line 4671). It starts from generic `x86_pmu_hw_config()`, then layers Intel-specific rules:

- BTS configuration and mutual exclusion;
- initial sample period estimation in frequency mode;
- precise-event / PEBS aliasing, reload, large-PEBS, PEBS-via-PT, and PEBS counter-group rules;
- branch-stack and branch-counter logging constraints;
- ACR group validation and dynamic counter restrictions;
- topdown slots/metric rules;
- mem-loads auxiliary-event requirements on platforms that need it;
- `ANY` thread filtering checks.

Some models further wrap this in `hsw_hw_config()` or `adl_hw_config()` to add TSX checkpointing or hybrid-core differences (lines 5152 and 5421).

### Scheduling and constraint resolution

When perf asks for counter constraints, `intel_get_event_constraints()` combines several layers (line 4242):

1. `intel_vlbr_constraints()` and `intel_bts_constraints()` handle synthetic/fixed BTS and virtual LBR events.
2. `intel_shared_regs_constraints()` reserves shared extra MSRs if needed.
3. `intel_pebs_constraints()` applies precise-event restrictions.
4. `x86_get_event_constraints()` falls back to table-driven architectural/model constraints.
5. `intel_get_excl_constraints()` may then narrow the mask dynamically for HT errata or per-event dynamic restrictions.

Scheduling itself is transactional when HT exclusivity is active: `intel_start_scheduling()` locks shared state, `intel_commit_scheduling()` records whether an assigned counter is used in shared or exclusive mode, and `intel_stop_scheduling()` releases the lock (lines 4030, 4060, 4086).

Late setup exists for event groups that need post-assignment translation. `intel_pmu_late_setup()` triggers PEBS late setup and ACR late setup after counter assignment; the ACR code converts user `config2` masks into physical counter masks based on `cpuc->assign[]` (lines 3385 and 3341).

### Runtime enable/disable/read/update

`intel_pmu_enable_event()` and `intel_pmu_disable_event()` program GP, fixed, BTS, VLBR, and metric counters according to index type, while also maintaining host/guest masks, checkpointed-counter tracking, PEBS enablement, ACR configuration, and CFG_C state for architectural PEBS (lines 3291 and 2815). Bulk enable/disable uses `intel_pmu_enable_all()` / `intel_pmu_disable_all()` with variations for Nehalem workarounds or TSX force-abort handling (lines 2518, 2551, 2672, 2698).

Reads are specialized in `intel_pmu_read_event()` (line 3062). Regular counters use `x86_perf_event_update()`, but topdown or PEBS-counter-group events temporarily disable the PMU and drain PEBS or update `MSR_PERF_METRICS`/fixed counter 3 as a group to keep slot and metric values coherent.

Period management is similarly split: `intel_pmu_set_period()` and `intel_pmu_update()` dispatch topdown events to static-call implementations and normal counters to generic x86 helpers (lines 3428 and 3436). `intel_pmu_save_and_restart()` is the PMI-safe rearm path and contains special logic for checkpointed counters to avoid repeated abort-overflow loops (line 3411).

### PMI/NMI handling

`intel_pmu_handle_irq()` is the local-APIC NMI handler for Intel PMU interrupts (line 3689). Its sequence is:

1. Save whether the PMU was enabled.
2. Acknowledge the APIC at an architecture-specific stage (early, late, or mid-ack).
3. Disable BTS and all PMU counting.
4. Drain BTS state and read global PMU overflow status.
5. Loop until status is clear, acknowledging status, reading LBR state, and passing the bits to `handle_pmi_common()`.
6. Reset the PMU if the interrupt loops too many times.
7. Restore PMU state and unmask the APIC NMI at the required point.

`handle_pmi_common()` is where most semantics live (line 3527). It explicitly separates:

- PEBS buffer overflow and architectural PEBS threshold handling;
- guest PEBS injection for KVM via `x86_pmu_handle_guest_pebs()`;
- Intel PT PMI handling;
- topdown/perf-metrics overflow handling;
- per-counter overflow processing, including PEBS-counter-group ordering and branch stack sample capture.

The code intentionally removes PEBS-enabled counters from the ordinary overflow mask and forces them through PEBS draining to avoid generating non-precise shadow samples from PEBS events.

## Dependencies

- Core kernel and perf infrastructure: this file depends on the generic x86 perf layer in `../perf_event.h` and on callback contracts embedded in the global `x86_pmu` descriptor (include at line 28; widespread `x86_pmu_*` helpers throughout).
- CPU feature and topology interfaces: CPUID enumeration, feature flags, model IDs, SMT topology, hybrid CPU type detection, and microcode checks all drive behavior (`update_pmu_cap()` line 5928, `find_hybrid_pmu_for_cpu()` line 5986, microcode quirks around lines 6450-6551).
- MSR access helpers: nearly every runtime path uses `rdmsrq*`, `wrmsrq*`, or `msr_*_bit` to control PMCs, PEBS, debug store, TSX force-abort, LBR, and debug control registers.
- PEBS, LBR, BTS, Intel PT, and KVM hooks are external subsystems integrated through helper calls and static-call targets such as `intel_pmu_pebs_*`, `intel_pmu_lbr_*`, `intel_pt_interrupt()`, `perf_guest_handle_intel_pt_intr()`, and guest-switch MSR arrays (`intel_guest_get_msrs()` line 5022).
- Sysfs PMU exposure depends on the perf PMU device model via `PMU_FORMAT_ATTR`, `EVENT_ATTR_STR`, visibility callbacks, and attribute groups assembled in `attr_update` / `hybrid_attr_update` (lines 5515, 7041, 7327).

## Integration Points

- Perf core integration is through the `struct x86_pmu` callback tables `core_pmu` and `intel_pmu`, which this file fills with Intel-specific implementations for event lifecycle, interrupt handling, guest-switch handling, scheduling constraints, and CPU hotplug operations (lines 6310 and 6353).
- CPU hotplug integration flows through `cpu_prepare`, `cpu_starting`, `cpu_dying`, and `cpu_dead`, allowing allocation of shared/exclusive state, initialization of PEBS buffers and debug store, PMU-family binding on hybrid CPUs, and cleanup on offline (lines 5672, 6095, 6210, 6222).
- KVM integration is explicit in `intel_guest_get_msrs()` and `core_guest_get_msrs()`, which construct atomic host/guest MSR switch lists for `GLOBAL_CTRL`, `PEBS_ENABLE`, `DS_AREA`, and `PEBS_DATA_CFG` depending on host PEBS, guest PEBS, and cross-mapped counters (lines 5022 and 5102).
- Sysfs/user ABI integration comes from architectural format descriptors (`event`, `umask`, `any`, `eq`, `metrics_clear`, `offcore_rsp`, `ldlat`, `frontend`, `snoop_rsp`, `acr_mask`) and event aliases such as `mem-loads`, topdown metrics, TSX events, and hybrid-encoded event strings (lines 5515-5528, 6268-6274, 6973, 517-564, 6652-7166).
- Hybrid PMU integration is handled by per-type PMU descriptors (`cpu_core`, `cpu_atom`, `cpu_lowpower`) plus PMU filtering/attribute visibility so each PMU device only exposes the events and formats valid for its core type (lines 7414-7456, 7224-7337).

## Risks

- The ACR late-setup path contains an explicit `FIXME`: its parsing relies on `cpuc->event_list[]` containing only active events, and disabling one ACR event can shift bit positions in remaining members. The file treats this as acceptable only because ACR sampling currently assumes all group members stay active (line 3347).
- Interrupt handling can get stuck in a PMI loop; after 100 iterations the code warns once, prints perf debug data, and forcibly resets PMU state. That is a defensive recovery path, but it also signals that misprogrammed status or counter state can wedge the interrupt flow (lines 3718-3730).
- Shared extra-register allocation is stateful and cross-thread/core in some modes. The code has to special-case “fake” PMU contexts used for validation to avoid corrupting event state, which suggests subtle correctness risks if allocation and validation paths diverge (lines 3828-3926).
- PEBS and topdown handling depend on strict ordering. The PMI path must drain PEBS before processing regular overflow for PEBS counter groups, and topdown updates must read or reset fixed counter 3 and `MSR_PERF_METRICS` carefully to avoid double-accounting or lost deltas (lines 2985-3057, 3527-3686).
- Model-specific errata and microcode dependencies are pervasive: Nehalem reset sequences, Sandy Bridge PEBS microcode gating, Haswell/Broadwell minimum period quirks, TSX force-abort restrictions, and PEBS isolation checks all affect correctness. A missing model/stepping quirk here would directly change counter behavior or safety (lines 2612-2676, 6450-6551, 5475-5513, 5309-5343).
- MSR accessibility is not assumed under virtualization. The file actively probes extra-reg and LBR MSRs and disables features when accesses are unsafe; this avoids faults, but it also means feature availability can change based on hypervisor implementation rather than CPU model alone (lines 6516-6540, 7391-7407, 8514-8539).

## Test and Build Signals

- The file is built as a normal kernel C translation unit with many compile-time registrations and structure initializers rather than standalone tests. The strongest “build signals” are the callback-table initializers (`core_pmu`, `intel_pmu`), static-call declarations, and `subsys_initcall(fixup_ht_bug)` registration, all of which must type-check against the surrounding perf/x86 infrastructure (lines 2813, 2906, 3060, 3195, 3289, 6310, 6353, 8606).
- There are many internal consistency checks intended to fire at boot or runtime rather than in unit tests: `WARN_ON_ONCE()` around invalid PMU states, mask overflows, hybrid PMU mismatches, and scheduling assumptions; `pr_warn()` / `pr_info()` diagnostics for unsupported dynamic constraints, disabled events, or errata workarounds; and `intel_pmu_check_event_constraints_all()` / `intel_pmu_check_extra_regs()` validation passes during initialization (lines 5776-5870, 7391-7407, 8499-8539).
- Sysfs exposure logic is also a practical integration signal. Visibility callbacks such as `evtsel_ext_is_visible()`, `td_is_visible()`, `acr_is_visible()`, and the hybrid visibility helpers encode feature gating that userspace tools depend on; a broken initialization path would surface as missing or inappropriate event/format files rather than a compile error (lines 5551-5590, 6948-7040, 7224-7337).
- The source contains explicit runtime fallbacks for unsupported hardware states, such as disabling LBR, removing unavailable architectural events, turning off PEBS on errata-affected CPUs, and disabling HT-exclusive scheduling workarounds when SMT is absent. Those fallbacks indicate expected field validation happens largely through boot-time probing and live PMU behavior instead of isolated tests (lines 6560-6591, 8573-8606).
