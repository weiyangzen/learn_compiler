# Research: sources/linux/tools/testing/selftests/kvm/lib/arm64/gic.c

## Purpose
This file provides the architecture-neutral guest-facing ARM GIC wrapper used by ARM64 KVM selftests. It selects a concrete GIC implementation, initializes distributor/CPU state once, and exposes interrupt control helpers to test guest code.

## Important APIs/data structures
The central data structure is the static `const struct gic_common_ops *gic_common_ops`, populated with `gicv3_ops` for `GIC_V3`. A static `struct spinlock gic_lock` serializes one-time distributor initialization across vCPUs. Public APIs include `gic_init()`, `gic_irq_enable()`, `gic_irq_disable()`, `gic_get_and_ack_irq()`, `gic_set_eoi()`, `gic_set_dir()`, priority controls, active/pending controls, configuration, and group selection.

## Control flow
`gic_init()` reads the guest vCPU ID, validates inputs, calls `gic_dist_init()`, and then calls the selected per-CPU init callback. `gic_dist_init()` takes the spinlock, returns early if another vCPU already initialized the distributor, selects GICv3 operations, invokes `gic_init(nr_cpus)`, publishes `gic_common_ops`, issues `dsb(sy)`, and releases the lock. All other exported functions assert that initialization has occurred and dispatch through the function table.

## Dependencies
The wrapper depends on `gic_private.h` for the operation table, `gic.h` for public GIC types, `processor.h` for `guest_get_vcpuid()` and barriers, `spinlock.h`, and `kvm_util.h` for guest assertions.

## Integration points
The concrete implementation currently integrated is `gic_v3.c`. Tests call this wrapper instead of directly programming GICv3 registers, allowing most interrupt tests to depend on a stable interface.

## Risks
Only GICv3 is selected; other enum values fail via `GUEST_ASSERT`. Correctness depends on the spinlock and barrier making the initialized operation table visible to all vCPUs before they use it.

## Test/build signals
Build requires ARM64 GIC headers and the guest spinlock implementation. Runtime failures appear as guest assertion exits if the type is unsupported, `nr_cpus` is zero, or a wrapper is used before `gic_init()`.
