# Research: sources/linux/arch/powerpc/kernel/mce_power.c

## Purpose
Provides the Power7/Power8/Power9/Power10 CPU-side machine-check decode and limited recovery logic for PowerPC. It translates SRR1 and DSISR patterns into typed `mce_error_info` records, attempts targeted flush/reload recovery for translation structures, and hands the result to the generic MCE event logger.

## Important APIs/Data Structures
Important externally used entry points are `addr_to_pfn`, `flush_and_reload_slb`, `flush_erat`, and the early handlers `__machine_check_early_realmode_p7/p8/p9/p10`. Core tables are `struct mce_ierror_table` and `struct mce_derror_table`, which map CPU-family-specific bit patterns to error type, subtype, severity, initiator, and whether NIP or DAR is meaningful. Internal helpers include `mce_handle_ierror`, `mce_handle_derror`, `mce_find_instr_ea_and_phys`, `mce_handle_ue_error`, and `mce_handle_error`.

## Control Flow
An early real-mode machine-check entry chooses the CPU-family wrapper, which may pre-normalize SRR1/DSISR quirks and then calls `mce_handle_error`. That function selects the instruction-side or data-side decoder, optionally flushes SLB/TLB/ERAT state when the error is potentially recoverable, tries UE-specific exception-table or platform recovery, and finally calls `save_mce_event` with the decoded metadata and best-effort effective/physical addresses. For data-side UEs without a direct DAR, `mce_find_instr_ea_and_phys` reads and analyzes the faulting instruction in real mode to reconstruct the accessed address.

## Dependencies
Depends on PowerPC MMU internals, page-table walking, instruction analysis and emulation helpers, PACA guest-state checks, exception-table fixups, and platform callbacks such as `ppc_md.mce_check_early_recovery`. Behavior differs across hash vs radix MMU, guest vs host context, and POWER generation.

## Integration Points
This file is the decode engine used by the generic machine-check entry path in `mce.c`. It also interacts with KVM guest-state tracking through `get_paca()->kvm_hstate.in_guest`, page tables for PFN discovery, and architecture translation caches through SLB/ERAT/TLB flush helpers.

## Risks
All of this runs in real mode during or immediately after machine-check entry, so address translation, instruction reads, and page-table walks are inherently fragile and can recurse if they fault. CPU-family tables must exactly match hardware semantics; a wrong severity or address-valid bit can turn a fatal error into false recovery or mask a meaningful physical address. The code also intentionally special-cases odd POWER9/POWER10 async-store patterns, which are easy places for generation-specific regressions.

## Test/Build Signals
Build signals come from MMU configuration (`CONFIG_PPC_64S_HASH_MMU`, radix support) and KVM handler support. Runtime evidence includes successful recovery from SLB/ERAT/TLB machine checks, correctly classified MCE printouts, and UE events that carry effective or physical addresses into the generic logger. Failures surface as repeated machine-check loops, “unknown” error classifications, or crashes during attempted recovery.
