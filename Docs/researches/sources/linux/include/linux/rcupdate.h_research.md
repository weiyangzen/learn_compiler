# Research: sources/linux/include/linux/rcupdate.h

## Purpose
This header is the main public RCU API surface for vanilla RCU: callbacks, grace-period synchronization, read-side critical sections, pointer publication/dereference primitives, lockdep checks, Tasks RCU hooks, no-CB support, and RCU-delayed freeing helpers.

## Important APIs/data structures
Core APIs include `call_rcu`, `synchronize_rcu`, `call_rcu_hurry`, `rcu_init`, CPU/no-CB helpers, Tasks RCU macros/functions, `cond_resched_tasks_rcu_qs`, and `rcu_softirq_qs_periodic`. Pointer APIs include `RCU_INITIALIZER`, `rcu_assign_pointer`, `rcu_replace_pointer`, `rcu_access_pointer`, `rcu_dereference*`, `rcu_dereference_protected`, `RCU_INIT_POINTER`, and `RCU_POINTER_INITIALIZER`. Read-side APIs include `rcu_read_lock/unlock`, BH and sched variants, no-trace variants, and migrate-safe variants. Freeing helpers include `kfree_rcu`, `kvfree_rcu`, might-sleep variants, and `kvfree_call_rcu`. Debug helpers include lockdep maps, `RCU_LOCKDEP_WARN`, RCU read-held checks, `rcu_head_init`, and `rcu_head_after_call_rcu`.

## Control flow
Writers publish initialized objects with `rcu_assign_pointer()`, readers enter an RCU read-side critical section and dereference with the proper accessor, and removers wait with `synchronize_rcu()` or defer reclamation with `call_rcu()`/`kfree_rcu()`. Configuration selects Tree or Tiny RCU implementation headers.

## Dependencies
It includes compiler, atomic, irqflags, scheduler, bottom-half, lockdep, cleanup, processor, and context-tracking headers. It conditionally depends on Tree RCU or Tiny RCU implementation headers and many RCU-related config options.

## Integration points
Nearly every lockless read-mostly kernel subsystem uses this header. It also integrates with sparse annotations, lockdep, scheduler quiescent-state reporting, softirq/preempt semantics, and memory-ordering primitives.

## Risks
Using `RCU_INIT_POINTER()` where `rcu_assign_pointer()` is required can expose partially initialized objects. RCU protects pointer traversal, not object lifetime after the read-side section unless references are acquired. Different dereference variants require matching read-side or update-side protection.

## Test/build signals
Signals include Tree and Tiny RCU builds, lockdep/prove-RCU tests, RCU torture tests, pointer publication litmus coverage, callback and barrier tests, no-CB CPU offload, Tasks RCU coverage, and delayed-free tests for both embedded-head and headless forms.
