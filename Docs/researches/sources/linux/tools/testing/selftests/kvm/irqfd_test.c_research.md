# Research: sources/linux/tools/testing/selftests/kvm/irqfd_test.c

## Purpose
Tests KVM IRQFD assignment/deassignment behavior, especially duplicate eventfd rejection and races with eventfd close/recreate across two VMs.

## Important APIs/data structures
Global `vm1`, `vm2`, `__eventfd`, and `done`; GSI base constants; helpers `juggle_eventfd_secondary()`, `secondary_irqfd_juggler()`, and `juggle_eventfd_primary()`.

## Control flow
`main()` requires a default irqchip, creates two one-vCPU VMs, verifies that assigning one eventfd to multiple GSIs/VMs returns `EBUSY`, verifies deassign tolerates valid unassigned eventfds, then races a secondary thread against repeated primary close/recreate and IRQFD operations.

## Dependencies
Uses pthreads, eventfd helpers, `READ_ONCE`/`WRITE_ONCE`, and KVM utility IRQFD wrappers from `kvm_util.h`.

## Integration points
Exercises common `__kvm_irqfd()`, `kvm_irqfd()`, `kvm_new_eventfd()`, and architecture default irqchip support.

## Risks
The test intentionally accepts `EBADF` and occasional success in the secondary due to fd reuse races; tightening those checks would create false failures.

## Test/build signals
Requires in-kernel irqchip support. Pass indicates KVM handles duplicate IRQFD assignment, deassignment, and close races without unexpected errors.
