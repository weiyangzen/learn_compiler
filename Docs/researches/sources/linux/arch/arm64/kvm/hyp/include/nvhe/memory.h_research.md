# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/memory.h

## Purpose
This header defines the core page-state encoding and helper conversions used by pKVM to reason about memory ownership in hyp metadata and guest PTE software bits.

## Important APIs/Data Structures
- `enum pkvm_page_state` distinguishes owned, shared-owned, shared-borrowed, `PKVM_NOPAGE`, and `PKVM_POISON`.
- `struct hyp_page` stores refcount, order, host and hyp ownership state, and a guest-sharing count.
- Helpers include `pkvm_mkstate()`, `pkvm_getstate()`, phys/virt/pfn/page conversion macros, state getters/setters, and refcount helpers like `hyp_page_ref_inc()` and `hyp_page_ref_dec_and_test()`.

## Control Flow
- State helpers encode or decode ownership into pgtable software bits or the vmemmap metadata.
- Refcount helpers implement guarded increment/decrement semantics for pages tracked by hyp.
- Hyp-state storage uses a complemented bit encoding so a zeroed vmemmap naturally represents `PKVM_NOPAGE`.

## Dependencies
- Uses pgtable protection bits and generic page constants from `asm/kvm_mmu.h` and `asm/page.h`.

## Integration Points
- The allocator, memory-protection logic, and pKVM ownership transitions all consume this metadata model.
- `hyp-constants.c` exports `sizeof(struct hyp_page)` for assembly/build consumers.

## Risks
- This encoding is foundational; changing bit assignments without updating all users would silently corrupt ownership checks.
- The complemented hyp-state encoding is subtle and easy to misuse.

## Test/Build Signals
- Includes `BUILD_BUG_ON(sizeof(struct hyp_page) != sizeof(u64))` in `hyp_phys_to_page()`, enforcing compact vmemmap layout.
- Runtime misuse tends to fail through `BUG_ON` in refcount helpers or through pKVM state validation elsewhere.
