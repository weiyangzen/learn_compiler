# Research: sources/linux/arch/s390/include/asm/mmu.h

## Purpose
Defines the s390 `mm_context_t` payload embedded in each `mm_struct`, capturing address-space control elements, guest-mapping state, CPU attachment, flush coordination, and secure-guest/COW-sharing state.

## Important APIs/data structures
The main structure is `mm_context_t`, with fields such as `cpu_attach_mask`, `flush_count`, `gmap_list`, `gmap_asce`, `asce`, `asce_limit`, `vdso_base`, `protected_count`, and `allow_cow_sharing`. `INIT_MM_CONTEXT(name)` provides static initialization hooks.

## Control flow
There is no active logic here, but the fields define how MMU context switching and gmap/KVM interactions work: CPUs attach to an MM, flushes are counted and coordinated, ASCE values are loaded into control registers, and COW sharing can be disabled for guest/security reasons.

## Dependencies
Depends on cpumasks, atomics, list heads, and exception-table infrastructure through the include chain.

## Integration points
Consumed heavily by `asm/mmu_context.h`, page-table allocation/upgrade code, gmap/KVM helpers, and any code that needs to distinguish protected guest address spaces or forbid zeropage/COW sharing.

## Risks
This structure is part of core process address-space state. Adding fields is cheap, but changing semantics around `asce_limit`, `flush_count`, or `allow_cow_sharing` can destabilize both generic MMU behavior and guest-memory interactions.

## Test/build signals
Signals come from correct address-space initialization, switching, flushing, and guest memory behavior. There are no direct self-tests in the header itself.
