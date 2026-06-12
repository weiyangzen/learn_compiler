# Research: sources/linux/arch/powerpc/include/asm/paravirt.h

## Purpose
Provides PowerPC paravirtualization helpers for shared-processor guests, mainly around yield/preemption detection, stolen time, and hypervisor confer/prod operations.

## Important APIs/data structures
- `shared_processor` static key and `is_shared_processor()` gate shared-LPAR behavior.
- `paravirt_steal_clock()` exposes stolen-time accounting when enabled.
- `yield_count_of()`, `yield_to_preempted()`, `yield_to_any()`, `prod_cpu()`, `is_vcpu_idle()`, `vcpu_is_dispatched()`, and `vcpu_is_preempted()` are the core scheduling helpers.
- Fallback `___bad_*` stubs intentionally BUG-like on unsupported configurations.

## Control flow
On SPLPAR systems, helpers read `lppaca` state and issue `H_CONFER`/`H_PROD` hypercalls without tracing. `vcpu_is_preempted()` walks through a layered decision tree: dedicated vs shared mode, dispatch state, guest-idle state, and sibling-core behavior under PowerVM.

## Dependencies
Depends on jump labels, SMP helpers, PPC64 PACA/LPPACA/hvcall definitions, and optional KVM guest/cputhreads helpers.

## Integration points
Used by spinlock, scheduler, and time-accounting paths that need to cooperate with PowerVM-style hypervisor scheduling.

## Risks
The heuristics deliberately trade precision for cheap sampling. Misinterpreting yield-count or sibling-core rules can degrade lock behavior or make preemption detection noisy.

## Test/build signals
Signals include SPLPAR and non-SPLPAR builds, spinlock/scheduler coverage on shared-processor guests, and stolen-time accounting paths.
