# Research: sources/linux/arch/x86/kvm/pmu.h

## Purpose
`pmu.h` defines the generic x86 KVM PMU interface, helper macros, and inline policy helpers used by vendor PMU backends and the core PMU code. It is the shared contract for translating between vCPU state, PMCs, and PMU-global bookkeeping.

## Important APIs/data structures
- `struct kvm_pmu_ops` defines vendor hooks for PMC lookup, MSR handling, refresh/init/reset, PMI delivery, mediated PMU support, and key register bases/masks.
- Accessor macros: `vcpu_to_pmu()`, `pmu_to_vcpu()`, `pmc_to_pmu()`, `fixed_ctrl_field()`, and VMware pseudo-PMC IDs.
- Inline helpers include `kvm_pmu_has_perf_global_ctrl()`, `kvm_vcpu_has_mediated_pmu()`, `kvm_pmc_idx_to_pmc()`, `pmc_bitmask()`, `pmc_read_counter()`, `pmc_is_gp()`, `pmc_is_fixed()`, `kvm_valid_perf_global_ctrl()`, `get_gp_pmc()`, `get_fixed_pmc()`, `pmc_is_locally_enabled()`, `kvm_pmu_request_counter_reprogram()`, `reprogram_counters()`, `pmc_is_globally_enabled()`, and `kvm_pmu_is_fastpath_emulation_allowed()`.
- Declares the main PMU public API and the exported `kvm_pmu_cap`.

## Control flow
- The header’s inline helpers encode generic PMU policy:
- Counter reads combine software offsets, emulated counts, and perf-backed reads unless the vCPU uses a mediated PMU.
- PMC lookup uses a unified global index space where fixed counters are offset by `KVM_FIXED_PMC_BASE_IDX`.
- Reprogram requests set bits in per-vCPU PMU bitmaps and queue `KVM_REQ_PMU`.
- Fastpath emulation is allowed only when mediated PMU counters are not actively counting instructions via globally enabled PMCs.

## Dependencies
- Includes `linux/nospec.h` for speculation-safe array indexing and `asm/kvm_host.h` for PMU/PMC structure definitions.
- Assumes PMU MSR/bit definitions from x86 perf headers and KVM core state.

## Integration points
- Included by `pmu.c` and vendor-specific PMU implementations.
- Inline helpers are used by vCPU execution paths that need quick policy answers without calling into the heavier PMU core.

## Risks
- The unified PMC index model simplifies generic code but is easy to misuse with raw guest RDPMC indices; the header explicitly warns about that.
- Mediated vs. perf-backed PMU behavior diverges in several helpers, so call sites must not assume the same accounting model.

## Test/build signals
- The header contains detailed comments explaining index spaces and architectural assumptions, which are part of the intended contract.
- `array_index_nospec()` in MSR-to-PMC helpers signals attention to speculative execution safety.
