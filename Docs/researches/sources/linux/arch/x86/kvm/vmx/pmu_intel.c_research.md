# Research: sources/linux/arch/x86/kvm/vmx/pmu_intel.c

## Purpose
Implements Intel-specific KVM PMU behavior for VMX guests: PMU MSR emulation, RDPMC decoding, fixed/general-purpose counter refresh, PEBS/LBR capability filtering, mediated PMU load/put hooks, and PMI/LBR handling. It also explicitly disables LBR support for TDX vCPUs.

## Important APIs/Data Structures
- `struct kvm_pmu`, `struct kvm_pmc`: core per-vCPU PMU state and individual counters.
- `struct lbr_desc`: VMX-owned LBR metadata, backing `perf_event`, and MSR passthrough state.
- `intel_pmu_ops`: exported ops table wiring this implementation into generic KVM PMU code.
- `intel_rdpmc_ecx_to_pmc()`, `intel_pmu_get_msr()`, `intel_pmu_set_msr()`: main decode/emulation entry points.
- `intel_pmu_refresh()`: rebuilds guest-visible PMU capabilities from CPUID/MSR state.
- `vmx_passthrough_lbr_msrs()`: toggles direct LBR MSR access when host perf resources are actually active.

## Control Flow
- Initialization starts in `intel_pmu_init()`, which seeds GP/fixed PMC metadata and clears LBR state.
- `intel_pmu_refresh()` derives guest PMU version, counter counts/widths, PEBS/LBR availability, and reserved-bit masks from CPUID leaf `0xa`, CPUID `7`, and `IA32_PERF_CAPABILITIES`.
- Guest accesses route through `intel_pmu_get_msr()` / `intel_pmu_set_msr()` and `intel_rdpmc_ecx_to_pmc()`, which validate MSRs, mask values, and request reprogramming when controls change.
- LBR paths lazily create a pinned `perf_event` in `intel_pmu_create_guest_lbr_event()`, then either emulate reads/writes or remove MSR intercepts for passthrough if the host event is scheduled and active.
- PMI delivery uses `intel_pmu_deliver_pmi()` to emulate legacy `Freeze_LBR_On_PMI` behavior for PMU v2/v3 guests.
- Mediated PMU hooks save/restore global status and fixed-counter controls around guest entry/exit through `intel_mediated_pmu_load()` / `intel_mediated_pmu_put()`.

## Dependencies
- Generic KVM PMU helpers from `pmu.h`, VMX helpers from `vmx.h`, CPUID filtering from `cpuid.h`, and TDX checks from `tdx.h`.
- Host perf core APIs such as `perf_event_create_kernel_counter()` and `perf_event_release_kernel()`.
- VMX MSR interception helpers and VMCS writes for mediated PMU state.

## Integration Points
- Installed via `struct kvm_pmu_ops intel_pmu_ops`.
- Cooperates with generic PMU reprogramming through `kvm_pmu_request_counter_reprogram()` and `reprogram_counters()`.
- Shares guest LBR state with VMX entry code via `vmx_passthrough_lbr_msrs()`.
- Uses `is_td_vcpu()` guards so TDX guests never consume unsupported PMU/LBR flows.

## Risks
- LBR passthrough correctness depends on tight synchronization with host perf scheduling; stale passthrough state could expose host branch records or break guest reads.
- Reserved-bit validation is model-sensitive and tied to CPUID/MSR capability shaping; mismatches can produce guest ABI drift.
- Cross-mapped perf events and mediated PMU state depend on host perf behavior that KVM only partially controls.

## Test/Build Signals
- Build-time integration signal is the `intel_pmu_ops` table and extensive use of feature-gated helpers (`cpu_has_load_perf_global_ctrl()`, `boot_cpu_has()`).
- Runtime signals are ratelimited warnings on failed LBR passthrough/event creation and `WARN_ON_ONCE()` checks for unsupported PMU configurations.
- No standalone tests live in this file; confidence comes from KVM PMU selftests, nested PMU paths, and successful x86 KVM builds with perf support.
