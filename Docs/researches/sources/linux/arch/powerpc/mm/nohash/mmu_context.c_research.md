# Research: sources/linux/arch/powerpc/mm/nohash/mmu_context.c

## Purpose
- Implements ASID/context allocation for no-hash PowerPC MMUs, covering 8xx, 4xx/47x, and BookE-style CPUs that do not use the hash page table context model.
- Tracks which `mm_struct` owns each hardware context and decides when a context can be reused, stolen, or globally reset.

## Important APIs/Data Structures
- `switch_mmu_context()` is the hot path on address-space switches: it marks the incoming `mm` active, allocates or steals a context ID, clears stale state, and programs the hardware PID/TWB registers through `set_context()`.
- `context_map`, `context_mm`, `stale_map[]`, `next_context`, and `nr_free_contexts` are the core allocator state; `context_lock` serializes all mutations.
- `init_new_context()`, `destroy_context()`, and `mmu_context_init()` provide lifecycle hooks for `mm_struct` creation, teardown, and boot-time setup.

## Control Flow
- Boot initializes the bitmaps and owner arrays, reserves low context numbers, and installs CPU hotplug callbacks that allocate and free per-CPU stale maps.
- On a context switch, the code first reuses an existing `mm->context.id` when possible; otherwise it scans `context_map` for a free slot or falls into one of the steal paths.
- SMP stealing refuses to steal active contexts and instead marks the stolen ID stale on every CPU that ran the victim `mm`; UP stealing flushes locally or, on 8xx, can invalidate every context and restart allocation from the beginning.

## Dependencies
- Depends on low-level flush helpers from the no-hash TLB layer such as `local_flush_tlb_mm()` and `_tlbil_all()`.
- Consumes `mm_cpumask()`, CPU thread-sibling helpers, `kuap_is_disabled()`, and CPU hotplug registration from generic MM, SMP, and KUAP infrastructure.

## Integration Points
- Feeds hardware state used by the TLB invalidation code in `tlb.c` and by exception paths that assume `mm->context.id` is authoritative for the current address space.
- Shares `mm->context` storage with PTE fragment caching via `pte_frag_set()`.

## Risks
- The file itself documents scalability issues: one global raw spinlock protects all context allocation, which can become a bottleneck on larger SMP systems.
- Correctness depends on stale-map bookkeeping matching CPU/thread topology; missing a sibling thread would leave a reused PID live in another hardware thread's TLB.
- The allocator assumes finite static context space (`LAST_CONTEXT`) chosen at build time, not probed dynamically from runtime hardware capabilities.

## Test/Build Signals
- Build and behavior vary strongly by `CONFIG_PPC_8xx`, `CONFIG_PPC_47x`, `CONFIG_SMP`, `CONFIG_BOOKE`, and `CONFIG_PPC_KUAP`.
- Boot logs expose one concrete signal: `mmu_context_init()` prints the bytes reserved for context maps and the number of supported contexts.
- There are no dedicated self-tests in the file; the main validation signals are successful boot, CPU hotplug survival, and absence of TLB/context corruption under task switching.
