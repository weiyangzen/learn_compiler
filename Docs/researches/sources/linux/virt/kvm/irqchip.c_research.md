# Research: sources/linux/virt/kvm/irqchip.c

## Purpose

`irqchip.c` provides common KVM interrupt-routing support for in-kernel interrupt controllers. It maps guest system interrupt numbers (GSIs) to kernel routing entries, sends routed interrupts/MSIs, and replaces the VM's IRQ routing table under SRCU protection.

## Important APIs/Data Structures

- `struct kvm_irq_routing_table` stores:
  - `map[gsi]`: hlist of `struct kvm_kernel_irq_routing_entry` entries for each GSI.
  - `chip[irqchip][pin]`: reverse map from irqchip pin to GSI.
  - `nr_rt_entries`: allocated GSI map length.
- Public/common functions:
  - `kvm_irq_map_gsi()`
  - `kvm_irq_map_chip_pin()`
  - `kvm_send_userspace_msi()`
  - `kvm_set_irq()`
  - `kvm_set_irq_routing()`
  - `kvm_init_irq_routing()`
  - `kvm_free_irq_routing()`
- Weak architecture hooks:
  - `kvm_arch_irq_routing_update()`
  - `kvm_arch_can_set_irq_routing()`
- Architecture callbacks used but defined elsewhere include `kvm_set_routing_entry()`, `kvm_set_msi()`, and routed-entry `.set()`.

## Control Flow

IRQ injection starts with `kvm_set_irq()`, which takes an `irq_srcu` read lock, snapshots all routing entries for the requested GSI through `kvm_irq_map_gsi()`, then invokes each entry's `.set()` callback. Negative callback results are ignored for delivery accounting; nonnegative results are accumulated.

Userspace MSI injection builds a temporary MSI routing entry from `struct kvm_msi` and calls `kvm_set_msi()` when an in-kernel irqchip is active and flags are valid.

Routing replacement validates GSIs and flags, allocates a new flexible routing table, initializes the chip reverse map to `-1`, converts each userspace route through `setup_routing_entry()`, and publishes the table with `rcu_assign_pointer()` while holding `kvm->irq_lock`. After calling common and architecture routing update hooks, it waits for `irq_srcu` readers before freeing the old table.

## Dependencies

- `<linux/kvm_host.h>` supplies KVM structures and routing declarations.
- SRCU protects `kvm->irq_routing` readers.
- `kvm->irq_lock` serializes route publication and notifier updates.
- `<trace/events/kvm.h>` provides `trace_kvm_set_irq()`.
- Architecture-specific interrupt setup and delivery are delegated through KVM arch hooks.

## Integration Points

- `eventfd.c` uses `kvm_set_irq()`, `kvm_irq_map_gsi()`, `kvm_irq_map_chip_pin()`, and routing update callbacks for irqfd/resampler behavior.
- `kvm_main.c` exposes `KVM_SET_GSI_ROUTING` and `KVM_SIGNAL_MSI` ioctls that enter this file.
- In-kernel irqchip implementations provide routed-entry `.set()` callbacks and architecture route conversion.
- Ack notifiers use the `chip` reverse map to map irqchip pins back to GSIs.

## Risks

- Duplicate route rejection is subtle: a GSI may not map to the same irqchip pin twice, and non-irqchip routes are one-to-one.
- `kvm_set_irq_routing()` must not free the old table until all `irq_srcu` readers are gone.
- Reverse map entries must be initialized to `-1`; missed initialization can make ack-notifier lookups report bogus GSIs.
- The loop validates flags using the current `ue` pointer and then increments it; pointer handling must remain aligned with the allocated entry.
- Routing update hooks can affect irqfd cached entries, so lock ordering with `irqfds.lock` and `irq_lock` matters.

## Test/Build Signals

- Functional tests should cover route creation, replacement, duplicate rejection, MSI routes with invalid flags, and irqchip pin reverse lookup.
- Runtime tracing through `trace_kvm_set_irq()` gives delivery attempts.
- Build requires `CONFIG_HAVE_KVM_IRQ_ROUTING` users and architecture implementations for `kvm_set_routing_entry()` and interrupt delivery callbacks.
