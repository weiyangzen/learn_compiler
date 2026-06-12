# Research: sources/linux/arch/powerpc/kvm/book3s.h

## Purpose
This header is a narrow shared declaration point for Book3S-only cross-file helpers. It lets common code call into PR and HV-specific implementations without including heavier backend headers.

## Important APIs/data structures
The header declares HV memslot and age helpers (`kvmppc_core_flush_memslot_hv()`, `kvm_unmap_gfn_range_hv()`, `kvm_age_gfn_hv()`, `kvm_test_age_gfn_hv()`), PR MMU lifecycle and emulation entry points (`kvmppc_mmu_init_pr()`, `kvmppc_mmu_destroy_pr()`, `kvmppc_core_emulate_*_pr()`, `kvmppc_handle_exit_pr()`), PR module lifecycle (`kvmppc_book3s_init_pr()`, `kvmppc_book3s_exit_pr()`), and HV interrupt/MSR helpers. It also conditionally declares `kvmppc_emulate_tabort()` under transactional memory support.

## Control flow
There is no runtime logic here beyond the transactional-memory stub. The header mainly controls compile-time visibility: callers can invoke a real `kvmppc_emulate_tabort()` when `CONFIG_PPC_TRANSACTIONAL_MEM` is set, or a no-op inline stub otherwise.

## Dependencies
The declarations rely on KVM core types such as `struct kvm`, `struct kvm_vcpu`, and `struct kvm_memory_slot`, and on transactional-memory config state. The implementations live in other PowerPC KVM translation units.

## Integration points
`book3s.c`, PR MMU files, and HV MMU files all include this header to share small backend interfaces without creating circular includes. Its declarations are the compile-time contract linking the common Book3S layer with both PR and HV implementations.

## Risks
The risk surface is mostly API drift. If an implementation changes signature or semantics without updating this header, the break is immediate at build time; if semantics change but types do not, the common layer can call into the backend with stale assumptions.

## Test/build signals
The main signal is clean compilation across PR and HV configs, including `CONFIG_PPC_TRANSACTIONAL_MEM` and non-TM builds that exercise the inline stub path. There are no direct runtime behaviors in the header itself beyond ensuring the right symbol is available.
