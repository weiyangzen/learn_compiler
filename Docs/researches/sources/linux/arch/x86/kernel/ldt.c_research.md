# Research: sources/linux/arch/x86/kernel/ldt.c

## Purpose
This file manages per-process Local Descriptor Tables on x86 and implements the `modify_ldt` syscall. It allocates and installs immutable LDT snapshots, synchronizes them across CPUs, optionally maps them into PTI alias slots, and handles read/write/update semantics for legacy user descriptors.

## Important APIs/data structures
- `struct ldt_struct`: opaque per-mm LDT object, allocated/finalized/freed here.
- LDT switching helpers: `load_mm_ldt()`, `switch_ldt()`, `flush_ldt()`, `refresh_ldt_segments()`.
- Allocation/mapping helpers: `alloc_ldt_struct()`, `finalize_ldt_struct()`, `map_ldt_struct()`, `unmap_ldt_struct()`, `free_ldt_pgtables()`.
- Installation/lifecycle: `install_ldt()`, `free_ldt_struct()`, `ldt_dup_context()`, `destroy_context_ldt()`, `ldt_arch_exit_mmap()`.
- Syscall support: `read_ldt()`, `read_default_ldt()`, `write_ldt()`, `SYSCALL_DEFINE3(modify_ldt, ...)`.
- Locking is documented explicitly: `ldt_usr_sem` -> `mmap_lock` -> `context.lock`.

## Control flow
When a task with an LDT becomes active, `switch_ldt()` reloads LDTR through `load_mm_ldt()`, which either points the CPU directly at `ldt->entries` or, with PTI, at an alias slot in the PTI range. `write_ldt()` handles userspace updates by validating a `struct user_desc`, allocating a fresh `ldt_struct`, copying existing descriptors, writing the new entry, finalizing paravirt state, and mapping the new LDT into the alternate PTI slot if needed. `install_ldt()` then publishes the new pointer with release semantics and sends IPIs to all CPUs using the mm so they reload the new LDT, after which the old mapping is unmapped and freed. `read_ldt()` and `read_default_ldt()` provide raw or zero-filled views for syscall readers. Fork duplication uses `ldt_dup_context()` to clone the current immutable snapshot.

## Dependencies
- x86 descriptor and MMU context helpers such as `set_ldt()`, `clear_LDT()`, and PTI page table helpers.
- Paravirt LDT allocation/free hooks.
- CPU TLB state and `on_each_cpu_mask()` for synchronized reloads.
- Xen PV detection for 16-bit segment restrictions.

## Integration points
- Hooks into x86 context switch and mm teardown paths.
- Exposes the legacy `modify_ldt` ABI relied on by old userland and emulators.
- Cooperates with PTI by mapping LDTs into a dedicated alias region visible to both kernel and user page tables when needed.

## Risks
- LDT updates are snapshot-based and synchronized by IPIs; incorrect ordering could expose freed descriptors to running CPUs.
- PTI alias-slot management uses two slots and depends on correct flip/flop mapping during updates.
- 16-bit segment support is conditionally rejected, especially under Xen PV where ESPFIX64 is absent.
- Descriptor validation is limited to legacy ABI rules; userland can still request obscure but architecturally valid descriptors.

## Test/build signals
- Build coverage depends on x86 plus optional PTI/Xen configurations.
- Runtime validation includes successful `modify_ldt` reads/writes, context switch reloads, and forked mm duplication.
- PTI-specific sanity checks and warning paths provide diagnostics if mappings become inconsistent.
