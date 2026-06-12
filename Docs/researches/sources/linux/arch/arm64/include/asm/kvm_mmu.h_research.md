# Research: sources/linux/arch/arm64/include/asm/kvm_mmu.h

## Purpose
Declares the arm64 KVM MMU interface for EL2 VA layout, hypervisor mappings, stage-2 lifecycle, cache maintenance, and VTTBR/VTCR handling.

## Important APIs/Data Structures
Important interfaces include `kvm_compute_layout()`, `kvm_hyp_va_bits()`, `kern_hyp_va()`, `kvm_share_hyp()`, `create_hyp_mappings()`, `create_hyp_io_mappings()`, `kvm_stage2_unmap_range()`, `kvm_init_stage2_mmu()`, `kvm_handle_guest_abort()`, `kvm_mmu_init()`, `kvm_get_vttbr()`, `__load_stage2()`, `kvm_read_guest_lock()`, and the cache helpers `__clean_dcache_guest_page()` and `__invalidate_icache_guest_page()`.

## Control Flow
The file first explains how non-VHE EL2 carves its own VA space by masking and rotating kernel VAs, then exposes helpers to compute that layout and apply relocations. Runtime helpers support creation of hyp private, I/O, executable, and stack mappings, initialization and teardown of stage-2 MMUs, guest-abort handling, and safe cache/TLB sequencing. `kvm_get_vttbr()` composes VMID and PGD physical address, and `__load_stage2()` programs VTCR/VTTBR in EL2 with the required barrier for relevant CPU errata.

## Dependencies
Depends on arm64 page-table geometry, cache maintenance, MMU context code, KVM host/emulate/nested headers, and CPU capability checks such as FWB and speculative-AT workarounds.

## Integration Points
This header connects KVM’s generic memory-fault handling to the arm64 stage-2 implementation, while also linking host-side hyp mapping code, EL2 vector placement, and guest cache coherency maintenance.

## Risks
Address-space conversion and stage-2 sequencing are extremely sensitive. Wrong hyp VA masking, stale VTTBR composition, or incorrect cache/TLB maintenance can cause hard-to-debug guest memory corruption or EL2 faults. The helpers also embed architectural workarounds that must not regress.

## Test/Build Signals
Signals include guest boot and memory access across VHE/nVHE modes, functioning guest-abort recovery, successful stage-2 teardown/remap paths, and no coherency failures when faulting executable or writable pages into guests.
