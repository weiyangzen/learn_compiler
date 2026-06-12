# Research: sources/linux/arch/powerpc/kvm/book3s_32_mmu.c

## Purpose
This file implements guest-side 32-bit Book3S MMU semantics for PR KVM. It translates guest effective addresses using BATs, segment registers, and hash PTEGs, updates guest accessed/dirty bits, and installs the 32-bit MMU method table into `vcpu->arch.mmu`.

## Important APIs/data structures
The main entry point is `kvmppc_mmu_book3s_32_init()`, which populates MMU callbacks such as `xlate`, `mtsrin`, `mfsrin`, `tlbie`, `esid_to_vsid`, and `ea_to_vp`. Important internal helpers include `kvmppc_mmu_book3s_32_xlate_bat()`, `kvmppc_mmu_book3s_32_xlate_pte()`, `kvmppc_mmu_book3s_32_get_pteg()`, and the segment-register decoders `sr_vsid()`, `sr_valid()`, `sr_ks()`, and `sr_kp()`.

## Control flow
The translation path starts in `kvmppc_mmu_book3s_32_xlate()`. It first handles the magic-page override, then tries BAT translation, then primary and secondary hash PTEG lookup. PTE lookup reads a 16-word PTEG from guest memory, finds a matching PTE0 tag, derives permissions from PP plus segment protection state, and writes back accessed/dirty bits with single-byte stores to mimic hardware. `mtsrin()` stores the guest SR and triggers host segment remapping, while `tlbie()` flushes matching shadow HPTEs on all vCPUs.

## Dependencies
The file depends on generic KVM memory-access helpers, PowerPC SR/BAT definitions from `<asm/kvm_book3s.h>`, and the shadow-translation support implemented in `book3s_32_mmu_host.c`. It also relies on `kvmppc_get_sr()`, `kvmppc_mmu_map_segment()`, `kvmppc_mmu_pte_flush()`, and shared magic-page state in `vcpu->arch`.

## Integration points
This file is the guest-translation half of 32-bit PR KVM. Its `esid_to_vsid()` and `ea_to_vp()` outputs feed the host shadow hash mapping layer, and its methods are called by common emulation paths in `book3s.c` whenever guest translation is required.

## Risks
Permission handling is subtle because segment-register protection bits, PR state, BAT permissions, and hash PTE PP fields all combine. The magic-page fast path writes `pte->raddr` using partially initialized state, so it depends on surrounding conventions remaining stable. Because the file performs `copy_from_user()` and `put_user()` against guest-backed page tables, faults or races there can change emulation behavior.

## Test/build signals
Build coverage comes from `CONFIG_KVM_BOOK3S_32` and PR Book3S 64-bit builds that reuse some common patterns. Runtime signals include successful SR/BAT-heavy guest boot, correct permission faults, and observed guest A/C bit updates in hashed page tables. Debug instrumentation exists behind `DEBUG_MMU` and `DEBUG_MMU_PTE`.
