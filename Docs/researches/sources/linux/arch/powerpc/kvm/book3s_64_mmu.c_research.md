# Research: sources/linux/arch/powerpc/kvm/book3s_64_mmu.c

## Purpose
This file implements guest-side 64-bit Book3S hash-MMU behavior for PR KVM. It models guest SLB state, translates effective addresses through SLB plus hashed HPTE lookup, updates guest R/C bits, and installs the 64-bit MMU callback table.

## Important APIs/data structures
The entry point is `kvmppc_mmu_book3s_64_init()`. Core helpers include `kvmppc_mmu_book3s_64_find_slbe()`, `kvmppc_mmu_book3s_64_xlate()`, `kvmppc_mmu_book3s_64_get_pteg()`, `kvmppc_mmu_book3s_64_slbmte()`, `kvmppc_mmu_book3s_64_slbie()`, and `kvmppc_mmu_book3s_64_esid_to_vsid()`. The important data structure is the per-vCPU shadow SLB array in `vcpu->arch.slb[]`.

## Control flow
Translation starts by checking the magic page, then finding a valid SLB entry for the effective address. The file computes AVPN and PTEG location, scans primary and secondary HPTE groups, decodes page size and permissions, and writes back accessed and changed bits with single-byte stores to emulate hardware behavior. SLB manipulation callbacks update the in-memory SLB array and call into the host-shadow segment mapper, while `tlbie` and `slbie/slbia` invalidate shadow translations across vCPUs.

## Dependencies
The file depends on hash-MMU constants from `<asm/book3s/64/mmu-hash.h>`, shared Book3S MMU hooks from `asm/kvm_book3s.h`, and host-shadow helpers such as `kvmppc_mmu_map_segment()`, `kvmppc_mmu_flush_segment()`, and `kvmppc_mmu_pte_vflush()`. Some behavior depends on host page-size support, especially `CONFIG_PPC_64K_PAGES`.

## Integration points
This file is the guest-translation half of 64-bit PR KVM and pairs with `book3s_64_mmu_host.c`, which installs the corresponding host SLB and HPTE state. Its MMU methods are invoked by common emulation and fault paths through `vcpu->arch.mmu`.

## Risks
The code mixes several guest-visible subtleties: 256M versus 1T segments, multiple page sizes, privileged versus problem-state keys, and optional NX overrides. Bugs in SLB bookkeeping can cause wrong VSID generation or leave stale segments mapped, and the guest-page-table reads occur through guest memory, so races can alter emulation outcomes.

## Test/build signals
Build coverage comes from PR-capable 64-bit Book3S configs. Runtime signals include correct SLB instruction emulation, hashed guest boot, multi-page-size behavior, and correct permission faults. Traceability is limited to debug prints, so functional regression tests around SLB operations and hashed faults are especially valuable.
