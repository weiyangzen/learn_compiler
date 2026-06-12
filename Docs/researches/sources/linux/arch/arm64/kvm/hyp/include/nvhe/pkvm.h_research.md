# Research: sources/linux/arch/arm64/kvm/hyp/include/nvhe/pkvm.h

## Purpose
This header defines the core pKVM hyp-side VM and vCPU structures plus the management APIs for protected guests.

## Important APIs/Data Structures
- `struct pkvm_hyp_vcpu` embeds `struct kvm_vcpu`, keeps a backpointer to the untrusted host vCPU, and tracks whether the hyp vCPU is currently loaded.
- `struct pkvm_hyp_vm` embeds `struct kvm`, keeps a host backpointer, owns a guest stage-2 pgtable and allocator pool, and stores a flexible array of hyp vCPUs.
- Declares lifecycle APIs such as `__pkvm_reserve_vm()`, `__pkvm_init_vm()`, `__pkvm_init_vcpu()`, teardown helpers, lookup/reference helpers, and restricted guest trap handlers like `kvm_handle_pvm_hvc64()`.

## Control Flow
- The API shape implies a protected-VM lifecycle: reserve handle, initialize VM/vCPUs from host-owned shadow objects, load/put hyp vCPUs, and eventually tear down and reclaim pages.
- Inline helpers convert between vCPU and VM representations and check whether objects represent protected guests.

## Dependencies
- Includes `asm/kvm_pkvm.h`, `nvhe/gfp.h`, and `nvhe/spinlock.h`.

## Integration Points
- Memory-protection code, host/hyp trap handlers, and pKVM setup all depend on these structures.
- `hyp-constants.c` exports the structure sizes for assembly/build consumers.

## Risks
- Embedded host backpointers are explicitly untrusted and must never be treated as authoritative state.
- The flexible-array vCPU layout means allocation and size calculations must stay in sync across the tree.

## Test/Build Signals
- Build signal is broad because many pKVM units include this header.
- Runtime confidence comes from pKVM initialization, protected guest execution, and teardown paths.
