# Research: sources/linux/arch/powerpc/kvm/book3s_xive.h

## Purpose
This header defines the shared in-kernel data model for KVM’s POWER9 XIVE interrupt virtualization, covering both XICS-over-XIVE and native XIVE device modes. It describes per-source and per-vCPU interrupt state, exposes common helpers for queue access and VP/server lookup, and declares the shared service routines implemented across the companion XIVE source files.

## Important APIs/data structures
- `struct kvmppc_xive_irq_state` is the core per-guest-interrupt state: guest IRQ number, emulated IPI backing interrupt, optional passthrough interrupt binding, guest and actual target priority/server, PQ-related masking state, migration-save state, LSI tracking, and native XIVE `eisn`.
- `kvmppc_xive_select_irq()` chooses between the emulated IPI backing interrupt and a passthrough physical interrupt.
- `struct kvmppc_xive_src_block` groups `KVMPPC_XICS_IRQ_PER_ICS` interrupt states under a spinlock, mirroring XICS ICS partitioning.
- `struct kvmppc_xive` stores VM-global XIVE state: KVM/device pointers, VP block base, source blocks, queue provisioning parameters, save/restore counters, delayed-restore bookkeeping, queue map, flags, ops, and optional mmap address space tracking.
- `struct kvmppc_xive_vcpu` stores per-vCPU presenter state: server number, VP identifiers, per-priority event queues, IPI backing interrupt, CPPR/MFRR/pending state, escalation IRQs, delayed migration restore, and hcall statistics.
- Inline helpers implement server/source lookup, VP calculation, guest/host priority mapping, and queue entry consumption via `__xive_read_eq()`.
- Function declarations expose the common services split across `book3s_xive.c` and `book3s_xive_native.c`.

## Control flow
This header does not execute logic directly, but it defines the shared objects that drive all XIVE control flow:
- hcall handlers in `book3s_xive.c` mutate `kvmppc_xive_vcpu` CPPR/MFRR/pending state and scan per-priority queues.
- routing and masking logic operate on `kvmppc_xive_irq_state` fields under source-block locks.
- native userspace device operations in `book3s_xive_native.c` configure queues and sources using the same data structures.

## Dependencies
- Enabled only when `CONFIG_KVM_XICS` is set.
- Depends on XICS constants from `book3s_xics.h` and PowerPC XIVE kernel data types such as `struct xive_irq_data` and `struct xive_q`.
- Closely tied to generic KVM structures and Book3S-specific helpers like `kvmppc_pack_vcpu_id()`.

## Integration points
- Shared by both `book3s_xive.c` and `book3s_xive_native.c`.
- Interacts with generic KVM vCPU state through `vcpu->arch.xive_vcpu`, `xive_cam_word`, saved TIMA state, and pending interrupt flags.
- Forms the internal ABI for userspace-facing KVM XIVE and KVM XICS device implementations.

## Risks
- These structures carry concurrency-sensitive state used by MMIO fault handlers, guest hcalls, device ioctls, and guest entry/exit code; field semantics must remain stable across all those paths.
- Dual support for emulated and passthrough interrupts makes `kvmppc_xive_irq_state` particularly easy to misuse if callers forget to select the active backing interrupt.
- Migration/save-restore state (`saved_*`, `delayed_irq`, counters) is non-trivial and depends on system-wide sequencing rather than purely local invariants.

## Test/build signals
- Compile success across both XIVE modes is the first signal because many functions declared here are cross-file.
- Runtime signals include correct guest interrupt routing, queue scanning, passthrough mapping/unmapping, and migration-related state handling.
- Debugfs dumps and hcall statistics exported by the implementation provide practical observability for whether these structures are populated coherently.
