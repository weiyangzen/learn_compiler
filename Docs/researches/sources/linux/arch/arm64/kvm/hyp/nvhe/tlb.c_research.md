# Research: sources/linux/arch/arm64/kvm/hyp/nvhe/tlb.c

## Purpose
This file implements TLB invalidation helpers for host and guest stage-2 contexts in nVHE mode. It can temporarily switch the active VMID/stage-2 context at EL2, perform the required invalidations, and then restore the previous context safely.

## Important APIs/data structures
- `struct tlb_inv_context` snapshots the displaced MMU pointer plus workaround-related `TCR_EL1` and `SCTLR_EL1` values.
- `enter_vmid_context()` and `exit_vmid_context()` are the core context-switch wrappers.
- Exported invalidation helpers are `__kvm_tlb_flush_vmid_ipa()`, `__kvm_tlb_flush_vmid_ipa_nsh()`, `__kvm_tlb_flush_vmid_range()`, `__kvm_tlb_flush_vmid()`, `__kvm_flush_cpu_context()`, and `__kvm_flush_vm_context()`.

## Control flow
- Callers enter the requested VMID context, which may mean switching from the currently running guest to host stage-2 or vice versa.
- Barrier sequencing first makes page-table writes visible and drains old page-table walks, then applies erratum-specific EL1 MMU restrictions if needed.
- The file issues the appropriate Stage-2 and/or Stage-1 TLBI sequence, synchronizes completion with `dsb`/`isb`, and restores the prior stage-2 context and EL1 settings.

## Dependencies
- Uses per-CPU host data from `switch.c`, generic stage-2 load helpers, and architecture TLBI primitives.
- Special handling depends on `ARM64_WORKAROUND_SPECULATIVE_AT`.
- `mem_protect.c` and `hyp-main.c` invoke these functions when changing stage-2 mappings or VM lifecycle state.

## Integration points
- Host hypercalls exposed in `hyp-main.c` map almost directly onto these helpers.
- VM teardown in `pkvm.c` uses `__kvm_tlb_flush_vmid()` before recycling a VMID.
- Guest run code in `switch.c` relies on the same current-context conventions that `enter_vmid_context()` inspects.

## Risks
- Enter/exit context logic must match whether EL2 is currently in host or guest context; using it outside the expected call sites could restore the wrong stage-2.
- The workaround path temporarily forces or blocks EL1 walks; incorrect restoration would affect host or guest translation behavior after invalidation.
- IPA-only invalidations intentionally overflush Stage-1 because EL2 lacks the VA, which is safe but expensive.

## Test/build signals
- The presence of separate shareable (`ish`) and non-shareable (`nsh`) paths is a strong architectural correctness signal.
- Comments cite the speculative-AT workaround and barrier composition rules, which are the primary maintenance cues for this file.
