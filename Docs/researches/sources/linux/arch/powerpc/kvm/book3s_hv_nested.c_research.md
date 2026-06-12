# Research: sources/linux/arch/powerpc/kvm/book3s_hv_nested.c

## Purpose
This file implements nested KVM-HV support for Book3S POWER9+ in the original nested-v1 model. It lets an L1 guest hypervisor enter an L2 guest, manages shadow LPIDs and shadow radix page tables for nested guests, emulates nested TLB invalidation hypercalls, and resolves L2 page faults by translating through L1 partition-scoped radix state into L0 host mappings.

## Important APIs/Data Structures
- `kvmhv_enter_nested_guest()`: main L1-to-L2 transition path. It imports L2 register/HV state from L1 memory, runs the nested guest, and writes back the resulting state.
- `kvmhv_nested_init()` / `kvmhv_nested_exit()`: global nested setup and teardown. They choose nestedv2 if supported by firmware, otherwise install the pseries partition table used by nestedv1.
- `kvmhv_set_partition_table()` and `kvmhv_set_ptbl_entry()`: establish the L1 partition table contract and program shadow partition table entries for L2 LPIDs.
- `kvmhv_get_nested()` / `kvmhv_put_nested()` / `kvmhv_release_all_nested()`: lifecycle management for `struct kvm_nested_guest`.
- `struct kvm_nested_guest`: holds L1 LPID, shadow LPID, shadow radix page table, cached partition/process table state, per-guest TLB lock, refcounting, and flush bookkeeping.
- `kvmhv_nested_page_fault()`: nested radix fault handler. It translates L2 GPA via L1 partition tables, instantiates host mappings if needed, and inserts shadow PTEs.
- Nested reverse-map helpers such as `kvmhv_insert_nest_rmap()`, `kvmhv_update_nest_rmap_rc_list()`, and `kvmhv_remove_nest_rmap_range()`: track shadow nested mappings so host-side invalidations can find and update/remove nested shadow PTEs.
- `do_h_rpt_invalidate_pat()` and `kvmhv_do_nested_tlbie()`: emulate partition-scoped invalidations from nested guests.

## Control Flow
- `kvmhv_enter_nested_guest()` first rejects unsupported modes such as missing L1 partition table or illegal TM state, then reads `hv_guest_state` plus `pt_regs` from L1 guest memory.
- It byteswaps guest state when required, validates version and vCPU token, resolves the nested guest record with `kvmhv_get_nested()`, and refreshes cached partition table data if needed.
- L1 state is snapshotted with `kvmhv_save_hv_regs()`, then L2 register/HV state is loaded into the live vCPU. LPCR and HFSCR are filtered so L1 cannot expose facilities or privileged bits that L0 disallows.
- The file delegates actual execution to `kvmhv_run_single_vcpu()`. After exit, it captures updated L2 state, restores L1 state, merges consumed counters (`purr`, `spurr`, `ic`, `vtb`), and writes the updated L2 state back into L1 memory.
- If exit handling left `mmio_needed` set, `kvmhv_nested_mmio_needed()` rewrites MMIO bookkeeping so completion code updates the L2 GPR image already stored in L1 memory.
- Nested guest lifetime is IDR-backed. Allocation creates a shadow radix page table and a shadow LPID; teardown frees page tables, clears partition table entries, and returns the LPID.
- Nested TLB invalidation paths decode TLBIE/H_RPTI operands, then invalidate per-address shadow PTEs, full nested LPIDs, or all nested LPIDs depending on scope and flush type.
- Nested fault handling translates the L2 fault GPA through L1 partition-scoped radix tables, checks permissions and RC-bit semantics, looks up the corresponding host memslot/PTE, and creates a shadow nested mapping into the `shadow_pgtable`.

## Dependencies
- Generic KVM core guest-memory accessors: `kvm_vcpu_read_guest()`, `kvm_vcpu_write_guest()`, `kvm_read_guest()`, SRCU locking.
- PowerPC Book3S/KVM MMU helpers: radix tree walk, page-table allocation/free, TLB invalidation, RC-bit updates, and page instantiation.
- pseries and firmware interfaces: `plpar_guest_get_capabilities()`, `plpar_guest_set_capabilities()`, `H_SET_PARTITION_TABLE`, `H_TLB_INVALIDATE`, `pseries_rpt_invalidate()`.
- Kernel synchronization primitives: `mutex`, `spin_lock`, IDR, linked lists, refcount-like counters.
- Nestedv2 handoff: `kvmhv_nested_init()` enables the `__kvmhv_is_nestedv2` static key when the host firmware exposes the newer nested API.

## Integration Points
- Called from higher-level KVM HV run/exit logic when L1 issues nested hypercalls such as `H_ENTER_NESTED`, `H_SET_PARTITION_TABLE`, `H_COPY_TOFROM_GUEST`, `H_TLB_INVALIDATE`, and `H_RPT_INVALIDATE`.
- Shares `struct kvm_vcpu` state with the POWER9 entry path and TM handling; the code explicitly filters/propagates SRR, SPRG, HFSCR, PURR/SPURR, fault state, and transactional bits.
- Integrates with host-side memslot reverse maps so invalidations originating from L0 or L1 can find nested shadow mappings.
- Uses `kvm->arch.l1_ptcr` and `kvm->arch.kvm_nested_guest_idr`, so VM mode changes or VM teardown must call the nested release paths.

## Risks
- The file is state-dense: nested execution modifies live `vcpu->arch` state in place, then reconstructs L1 state after exit. Any missing field save/restore can corrupt L1 or L2 execution.
- Locking is split between `kvm->mmu_lock`, per-nested-guest `tlb_lock`, SRCU, and IDR operations. Ordering mistakes can cause stale shadow mappings or use-after-free.
- TLB invalidation semantics are subtle. The code mixes per-address invalidation, LPID-wide flushes, and special handling for firmware-backed nested flushes.
- Fault translation depends on L1 partition-scoped radix tables being readable and coherent. Bad cached partition table data or stale reverse maps can redirect faults incorrectly.
- TM state handling is only lightly mediated here; illegal suspended/transactional combinations are rejected, but the rest of TM semantics depend on the lower-level entry/exit code being correct.

## Test/Build Signals
- Compile-time signal: the file is only meaningful on Book3S HV/radix-capable PowerPC builds and interacts with `CONFIG_PPC_PSERIES` and nested-v2 feature detection.
- Runtime signal: successful nested boot/execution requires `kvmhv_nested_init()` to either enable nestedv2 or install the fallback partition table without firmware errors.
- Functional signal: nested hypercalls `H_ENTER_NESTED`, `H_TLB_INVALIDATE`, `H_RPT_INVALIDATE`, and nested MMIO/page-fault paths are the direct behavior to exercise.
- Maintenance signal: any change to `struct hv_guest_state`, `pt_regs` layout, LPCR/HFSCR filtering rules, or nested reverse-map formats should trigger focused regression coverage for nested entry/exit and invalidation behavior.
