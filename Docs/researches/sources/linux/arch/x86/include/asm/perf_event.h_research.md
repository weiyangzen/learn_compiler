# Research: sources/linux/arch/x86/include/asm/perf_event.h

## Purpose
Defines the x86 PMU contract used by the perf subsystem, spanning Intel architectural PMCs, TopDown metrics, PEBS record layouts, AMD IBS capabilities, and the exported x86 perf helper interfaces.

## Important APIs/Data Structures
- The early macro block defines the architectural event-select bitfields, fixed-counter indices, AMD raw-event masks, and vendor-specific extensions that perf uses when constructing hardware event encodings.
- CPUID decoding unions such as `cpuid10_*`, `cpuid35_*`, `cpuid28_*`, and `cpuid_0x80000022_ebx` describe how x86 code discovers PMU, LBR, and AMD extended perf capabilities.
- `struct x86_pmu_capability`, `struct pebs_*`, `struct arch_pebs_*`, `struct x86_perf_regs`, `struct perf_guest_switch_msr`, and `struct x86_pmu_lbr` are the core data structures shared with PMU drivers and interrupt handlers.
- Helpers like `use_fixed_pseudo_encoding()`, `is_metric_idx()`, and `is_topdown_idx()` encode the policy for pseudo fixed events and TopDown metrics.
- The exported hooks (`perf_get_x86_pmu_capability()`, `perf_get_hw_event_config()`, `perf_events_lapic_init()`, `x86_perf_rdpmc_index()`, `perf_guest_get_msrs()`, `x86_perf_get_lbr()`, `amd_pmu_enable_virt()`, `intel_pt_handle_vmx()`) are the handoff points into actual PMU implementations.

## Control Flow
Most of the file is declarative specification, but it still encodes control decisions: pseudo fixed encodings are recognized by helper predicates, perf guest virtualization hooks are only enabled under the appropriate config combinations, and low-power callbacks or IBS forwarding become either real entry points or stubs based on CPU/vendor support.

## Dependencies
- Includes: `<linux/static_call.h>`, `<asm/stacktrace.h>`.
- Configuration gates visible in this header: `CONFIG_X86_LOCAL_APIC`, `CONFIG_PERF_EVENTS`, `CONFIG_PERF_GUEST_MEDIATED_PMU`, `CONFIG_CPU_SUP_INTEL`, `CONFIG_CPU_SUP_AMD`, `CONFIG_PERF_EVENTS_AMD_BRS`.
- Externally supplied state or entry points referenced directly: `extern u32 get_ibs_caps(void)`, `extern int forward_event_to_ibs(struct perf_event *event)`, `extern void perf_events_lapic_init(void)`, `extern unsigned long perf_arch_instruction_pointer(struct pt_regs *regs)`, `extern unsigned long perf_arch_misc_flags(struct pt_regs *regs)`, `extern unsigned long perf_arch_guest_misc_flags(struct pt_regs *regs)`.
- Named types declared locally include `union cpuid10_eax`, `union cpuid10_ebx`, `union cpuid10_edx`, `union cpuid35_eax`, `union cpuid35_ebx`, `union cpuid28_eax`, `union cpuid28_ebx`, `union cpuid28_ecx`, ....
- Callable surface visible from this header includes `get_ibs_caps`, `forward_event_to_ibs`, `perf_events_lapic_init`, `perf_arch_instruction_pointer`, `perf_arch_misc_flags`, `perf_arch_guest_misc_flags`, `perf_get_x86_pmu_capability`, `perf_get_hw_event_config`, `perf_check_microcode`, `perf_clear_dirty_counters`, ....

## Integration Points
- Sits at the center of arch/x86 perf support: Intel PMU drivers, AMD PMU/IBS code, guest PMU mediation, PEBS/LBR consumers, and NMI-safe register collection all rely on these definitions.
- Touches stacktrace logic, local APIC perf delivery, static calls, and user-copy-in-NMI behavior.

## Risks
- The bit definitions here are hardware ABI. An incorrect mask or record layout can make perf collect nonsense while still 'working' enough to avoid obvious failures.
- Because the header spans Intel, AMD, PEBS, IBS, guest PMU virtualization, and TopDown metrics, edits can accidentally break one vendor path while improving another.

## Test/Build Signals
- Coverage should include Intel and AMD PMU builds, `CONFIG_PERF_EVENTS`, guest-mediated PMU variants, and paths that exercise PEBS, IBS, LBR, and TopDown metrics.
- Runtime signals are counter overflows, malformed samples, broken `rdpmc` indices, or missing guest PMU state rather than simple compile failures.
- The file is large and macro-dense, so transitive compile coverage from dependent arch/x86 objects is a stronger signal than isolated syntax checks.
