# Research: sources/linux/arch/x86/events/intel/pt.c

## Purpose
`pt.c` implements the Intel Processor Trace PMU for perf on x86. It discovers PT hardware capabilities, publishes the PMU and sysfs metadata, validates PT event configuration, manages AUX buffers backed by ToPA or single-range output, handles PT PMIs, and coordinates tracing state with VMX and perf's AUX infrastructure.

## Important APIs/Data Structures
- `intel_pt_validate_cap()` and `intel_pt_validate_hw_cap()` decode cached CPUID leaf 0x14 capability fields from `pt_pmu.caps`; they are exported for KVM-facing users.
- `struct pt_pmu` stores the PMU object plus cached PT caps, VMX/quirk flags, and timing data such as `max_nonturbo_ratio` and TSC:ART ratio.
- Per-CPU `struct pt` (`pt_ctx`) caches the active `perf_output_handle`, synchronized address filters, NMI/pause/resume flags, VMX state, and cached RTIT output MSR values.
- `struct pt_buffer`, `struct topa`, `struct topa_page`, and `struct topa_entry` model AUX buffer layout, including ToPA tables, current output position, head/data accounting, snapshot behavior, and STOP/INT marker placement.
- PMU callbacks are implemented by `pt_event_init()`, `pt_event_add()`, `pt_event_start()`, `pt_event_stop()`, `pt_event_del()`, `pt_event_snapshot_aux()`, `pt_buffer_setup_aux()`, and `pt_buffer_free_aux()`.
- Address-filter support is implemented by `pt_addr_filters_init()`, `pt_event_addr_filters_validate()`, `pt_event_addr_filters_sync()`, and `pt_config_filters()`.
- Interrupt and virtualization hooks are exposed via `intel_pt_interrupt()`, `intel_pt_handle_vmx()`, `cpu_emergency_stop_pt()`, and `is_intel_pt_event()`.

## Control Flow
- `pt_init()` is the module entrypoint (`arch_initcall`). It rejects systems without `X86_FEATURE_INTEL_PT`, refuses to attach if firmware/boot code already left PT enabled, initializes cached hardware state via `pt_pmu_hw_init()`, derives PMU capability flags from PT capabilities, wires perf callback pointers, and registers the `intel_pt` PMU.
- `pt_pmu_hw_init()` reads timing MSRs, detects CPU model quirks such as Broadwell's forced `BRANCH_EN`, checks VMX/PT coexistence support, populates `pt_pmu.caps` with CPUID leaf 0x14 data, and builds the dynamic sysfs `caps/` attribute group.
- Event admission starts in `pt_event_init()`, which checks PMU type, validates `attr.config` through `pt_event_valid()`, reserves the shared PT/LBR exclusivity slot with `x86_add_exclusive()`, allocates per-event address-filter storage, and sets `event->destroy`.
- `pt_event_start()` begins an AUX transaction with `perf_aux_output_begin()`, resets logical offsets/markers, programs output registers with `pt_config_buffer()`, then programs RTIT control state through `pt_config()`. Resume mode avoids reinitialization and only reenables tracing if the hardware status MSR permits it.
- `pt_config()` composes RTIT control bits from user config, privilege filtering, address-filter configuration, buffer mode, and branch tracing rules. It updates synchronization flags in a strict order so NMIs, pause, and resume paths do not race with start/stop.
- AUX buffer setup flows through `pt_buffer_setup_aux()`: snapshot-only buffers may use `pt_buffer_try_single()`, otherwise `pt_buffer_init_topa()` allocates and links ToPA tables, then `pt_buffer_reset_offsets()` and `pt_buffer_reset_markers()` keep perf's `aux_head` consistent with hardware write positions.
- `intel_pt_interrupt()` is the PT PMI handler. It ignores stale interrupts, stops tracing, translates hardware output registers back into logical offsets with `pt_read_offset()`, interprets status bits with `pt_handle_status()`, updates `aux_head` via `pt_update_head()`, closes the current AUX transaction, and, for still-active events, reopens the buffer and restarts tracing.
- `pt_event_stop()` disables NMI handling first, blocks future pause/resume, clears `TraceEn` with `pt_config_stop()`, and on update paths drains remaining bytes into perf. Snapshot reads use `pt_event_snapshot_aux()`, which temporarily halts tracing, copies a logical range from the circular AUX buffer, and conditionally resumes tracing afterward.
- `intel_pt_handle_vmx()` tracks VMXON/VMXOFF on each CPU. On CPUs where PT cannot trace across VMXON, it prevents RTIT reenable while VMX is active and marks the AUX record partial.

## Dependencies
- Depends on perf core AUX APIs such as `perf_aux_output_begin/end()`, `perf_output_copy_aux()`, `perf_get_aux()`, `perf_event_addr_filters_sync()`, and `perf_event_itrace_started()`.
- Uses x86 architectural support from `asm/intel_pt.h`, `asm/msr.h`, `asm/cpuid/api.h`, `asm/insn.h`, `asm/perf_event.h`, and `x86_add_exclusive()/x86_del_exclusive()` via the adjacent perf subsystem.
- Programs PT hardware through RTIT MSRs (`MSR_IA32_RTIT_CTL`, `...STATUS`, `...OUTPUT_BASE`, `...OUTPUT_MASK`, `...ADDRn_A/B`) and timing/platform MSRs.
- Uses core kernel facilities such as per-CPU storage, local counters, memory barriers, cpumasks, page allocators, sysfs attribute helpers, and ratelimited logging.

## Integration Points
- Registers the `intel_pt` PMU with perf and exposes sysfs `caps`, `format`, and timing attributes for user tools.
- Shares capability validation helpers with KVM via `EXPORT_SYMBOL_FOR_KVM`.
- Uses perf's AUX buffer contract for Intel PT trace collection, including snapshot semantics and wakeup/truncation signaling.
- Coordinates with x86 PT interrupt dispatch through `intel_pt_interrupt()` and with virtualization state management through `intel_pt_handle_vmx()`.
- Interacts with address-filter infrastructure by translating perf `perf_addr_filter` objects into RTIT address-range MSR programming.

## Risks
- Concurrency is delicate: `handle_nmi`, `pause_allowed`, and `resume_allowed` are used as lockless synchronization points between PMIs, perf callbacks, and VMX transitions. Ordering regressions can reenable tracing after stop or corrupt AUX accounting.
- ToPA bookkeeping is error-prone. Marker placement, wrap accounting, and single-entry ToPA recovery behavior depend on matching perf `aux_head` semantics exactly.
- Capability interpretation directly gates valid configs. Bugs in CPUID decoding or config validation can trigger #GP faults by programming unsupported RTIT bits.
- Single-range output is intentionally constrained to avoid known errata on post-Tiger Lake style systems. Removing that guard would risk silent trace corruption.
- Address filtering clamps non-canonical addresses intentionally; a misunderstanding there could create false negatives if future hardware semantics differ.

## Test/Build Signals
- Build signals: the file is guarded by `X86_FEATURE_INTEL_PT` checks and registered with `arch_initcall(pt_init)`. It relies on perf AUX PMU callback interfaces and exported KVM symbols compiling cleanly.
- Runtime signals: sysfs should expose `intel_pt` with populated `caps/`, `format/`, and timing attributes; PMIs should update AUX head without repeated `ToPA ERROR encountered` logs.
- Functional checks implied by the code include valid AUX snapshot behavior, pause/resume handling, address filter admission/reprogramming, and safe disable during VMX transitions or emergency stop paths.
