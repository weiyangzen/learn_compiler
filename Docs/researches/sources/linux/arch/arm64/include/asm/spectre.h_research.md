# Research: sources/linux/arch/arm64/include/asm/spectre.h

## Purpose
This header defines the arm64 software interface for Spectre, BHB, Meltdown, and related mitigation plumbing, especially the per-CPU branch predictor hardening hooks used on exception entry.

## Important APIs/data structures
Key items include `enum mitigation_state`, `enum arm64_hyp_spectre_vector`, `bp_hardening_cb_t`, `struct bp_hardening_data`, `DECLARE_PER_CPU_READ_MOSTLY(bp_hardening_data)`, the inline `arm64_apply_bp_hardening()`, and a large set of mitigation-query and alternative-patching function prototypes such as `arm64_get_spectre_v2_state()`, `spectre_v4_enable_task_mitigation()`, `is_spectre_bhb_affected()`, and `spectre_bhb_patch_*()`.

## Control flow
The critical inline path is `arm64_apply_bp_hardening()`: on exception entry it first checks the `ARM64_SPECTRE_V2` alternative capability, then calls the per-CPU hardening callback if present. The header also encodes the ordering-sensitive hypervisor vector slot enum, where slot 0 must remain the direct/no-mitigation vector.

## Dependencies
It depends on percpu and SMP infrastructure, `asm/cpufeature.h` for capability queries, and `asm/virt.h` for hypervisor-vector context.

## Integration points
Exception entry code, task setup (`spectre_v4_enable_task_mitigation()` is used in `asm/processor.h`), alternative patching, hypervisor vector selection, and firmware mitigation conduit selection all depend on this header.

## Risks
Mitigation selection is highly order- and capability-sensitive. The enum ordering for hypervisor vectors is a hard contract with vector tables. Entry-path hardening runs in hot and delicate contexts, so wrong callbacks or missing alternatives can either leave CPUs vulnerable or break exception handling.

## Test/build signals
Coverage comes from CPU feature probing, mitigation reporting, alternative-patching tests, and runtime validation on vulnerable and non-vulnerable CPUs. The inline entry hook has no self-checks beyond the alternative capability test, so correctness is judged by mitigation state reporting and stable exception entry.
