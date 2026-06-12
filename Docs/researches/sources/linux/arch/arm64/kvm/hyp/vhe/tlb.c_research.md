# Research: sources/linux/arch/arm64/kvm/hyp/vhe/tlb.c

## Purpose
This file implements VHE-side TLB maintenance for guest contexts and nested virtualization. It switches into the target VMID context, performs the required invalidation, and restores the host view afterwards.

## Important APIs/Data Structures
- `struct tlb_inv_context`: tracks the displaced stage-2 context, IRQ flags, and temporary `TCR_EL1`/`SCTLR_EL1` values.
- VMID flush APIs: `__kvm_tlb_flush_vmid_ipa()`, `__kvm_tlb_flush_vmid_ipa_nsh()`, `__kvm_tlb_flush_vmid_range()`, `__kvm_tlb_flush_vmid()`, `__kvm_flush_cpu_context()`, `__kvm_flush_vm_context()`.
- Nested TLBI emulation entrypoint: `__kvm_tlbi_s1e2()`.
- Context shims: `enter_vmid_context()`, `exit_vmid_context()`.

## Control Flow
- `enter_vmid_context()` disables IRQs, remembers the current stage-2 context if a different one is active, applies speculative-AT workarounds when required, loads the target stage-2 tables, clears `HCR_TGE`, and issues an `isb()`.
- Each flush API performs the appropriate barrier, enters the VMID context, executes one or more TLBI operations, synchronizes completion, and exits the VMID context.
- `__kvm_tlbi_s1e2()` remaps guest EL2 stage-1 TLB invalidation opcodes onto host EL1 invalidation instructions, upgrading shareability/nXS semantics as needed, and optionally performs the operation inside a provided VMID context.

## Dependencies
- Uses `<asm/tlbflush.h>` for TLBI primitives and `<asm/kvm_mmu.h>` for stage-2 context loading.
- Depends on VHE `HCR_EL2` semantics and ARM erratum handling for speculative stage-1 table walks.
- Called from page-table code and hyp exit handlers that need targeted TLB maintenance.

## Integration Points
- `hyp/pgtable.c` uses these helpers for stage-2 break-before-make and range flush operations.
- `hyp/vhe/switch.c` uses `__kvm_tlbi_s1e2()` to emulate trapped EL2 TLBI instructions for nested/VHE guests.

## Risks
- Ordering is central: the code must preserve the relationship between stage-2 invalidation, stage-1 invalidation, and barrier completion.
- Temporarily clearing `HCR_TGE` and modifying EL1 control registers is architecture-sensitive and tied to VHE assumptions.
- Opcode translation in `__kvm_tlbi_s1e2()` is exhaustive but table-driven by switch cases; missing encodings would silently return `-EINVAL`.

## Test/Build Signals
- The file contains the main runtime contract for VHE TLB invalidation and uses explicit `dsb`/`isb` fences as correctness signals.
- Build success requires the full matrix of TLBI opcode macros and helper intrinsics to match current headers.
