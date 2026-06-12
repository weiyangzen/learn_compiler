# Research: sources/linux/arch/mips/kvm/tlb.c

## Purpose
This file implements low-level TLB operations for KVM/MIPS, especially for VZ guests. It handles root-TLB invalidation of GPA mappings, guest-TLB lookup and save/restore, whole-TLB flushes, GuestID management, and Loongson-specific guest TLB invalidation helpers.

## Important APIs/Data Structures
- Global exports `GUESTID_MASK`, `GUESTID_FIRST_VERSION`, and `GUESTID_VERSION_MASK` expose GuestID-related masks to the rest of the subsystem.
- `kvm_vz_host_tlb_inv()` invalidates a root TLB entry corresponding to a guest GPA mapping.
- `kvm_vz_guest_tlb_lookup()` translates a guest virtual address to guest physical by probing the guest TLB.
- `kvm_vz_local_flush_roottlb_all_guests()` and `kvm_vz_local_flush_guesttlb_all()` invalidate root or guest TLB contents wholesale.
- `kvm_vz_save_guesttlb()` and `kvm_vz_load_guesttlb()` serialize and restore ranges of guest TLB entries through `struct kvm_mips_tlb`.
- `kvm_loongson_clear_guest_vtlb()` and `kvm_loongson_clear_guest_ftlb()` provide Loongson64-specific invalidation fast paths.

## Control Flow
- Many operations begin by disabling interrupts, stopping the hardware table walker, and temporarily setting root GuestID (`RID`) to match the active guest ID so host-side TLB operations target guest mappings.
- `_kvm_mips_host_tlb_inv()` probes the root TLB for a given `EntryHi`, then overwrites any match with a unique invalid entry.
- Guest TLB lookup saves clobbered guest CP0 TLB registers, probes for a matching guest entry, reads it back if found, restores the original state, then computes the GPA from `EntryLo` and `PageMask`.
- Whole-TLB flush routines iterate over every root or guest TLB slot, rewriting entries to unique invalid values while preserving or restoring the host/guest control registers they clobber.
- Save/load helpers copy ranges of guest TLB entries into or out of an in-memory buffer under the caller's disabled-interrupt context.

## Dependencies
- Depends on many low-level MIPS TLB and CP0 helpers from `asm/tlb.h`, `asm/tlbdebug.h`, `asm/mipsregs.h`, and `asm/mmu_context.h`.
- Uses generic KVM VCPU structures and exports symbols consumed by the rest of the KVM/MIPS subsystem.
- Root-ASID selection depends on `vcpu->kvm->arch.gpa_mm` and on CPU capabilities such as GuestID support.

## Integration Points
- `mmu.c` calls `kvm_vz_host_tlb_inv()` after changing GPA mappings.
- Guest TLB save/restore and flush helpers are used by VCPU state management and guest execution paths that need TLB synchronization.
- Loongson-specific helpers align with the Loongson64 backend and its guest TLB organization.

## Risks
- These operations run at a very low level with interrupts disabled and direct CP0 manipulation, so mistakes can corrupt host or guest translation state immediately.
- GuestID and HTW coordination are subtle; forgetting to stop HTW or clear `RID` would risk polluting root mappings or probing the wrong address space.
- `kvm_vz_guest_tlb_lookup()` explicitly notes it does not account for MIPS32 XPA PFN layout, which limits correctness on CPUs using that format.
- Guest and root TLB register save/restore sequences are hand-coded and architecture-specific, making portability and maintenance difficult.

## Test/Build Signals
- Exported symbols and unconditional build of `tlb.o` are strong build integration signals.
- Functional validation comes from correct guest memory translation, successful guest migration/save-restore of TLB state, and absence of stale mappings after flush/invalidate operations.
- Debug logging in host invalidation paths can confirm specific invalidations during MMU debugging.
