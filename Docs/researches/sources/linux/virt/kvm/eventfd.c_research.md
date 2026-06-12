# Research: sources/linux/virt/kvm/eventfd.c

## Purpose

`eventfd.c` connects KVM eventfd-based userspace interfaces to in-kernel interrupt and I/O mechanisms. Its irqfd half turns eventfd signals into guest interrupt injection, including resample notifications and optional IRQ bypass. Its ioeventfd half turns guest MMIO/PIO writes into eventfd signals for userspace devices.

## Important APIs/Data Structures

- irqfd state:
  - `struct kvm_kernel_irqfd`
  - `struct kvm_kernel_irqfd_resampler`
  - `irqfd_cleanup_wq`
  - `struct kvm_irqfd_pt`
- irqfd APIs:
  - `kvm_irqfd()`
  - `kvm_irqfd_release()`
  - `kvm_irq_routing_update()`
  - `kvm_notify_irqfd_resampler()`
  - `kvm_irq_has_notifier()`
  - `kvm_register_irq_ack_notifier()`
  - `kvm_unregister_irq_ack_notifier()`
  - `kvm_irqfd_init()` / `kvm_irqfd_exit()`
- ioeventfd state:
  - `struct _ioeventfd` stores address, length, bus, eventfd, datamatch, wildcard flag, and embedded `kvm_io_device`.
- ioeventfd APIs:
  - `kvm_ioeventfd()`
  - `kvm_eventfd_init()`
- Weak architecture hooks include `kvm_arch_irqfd_allowed()`, `kvm_arch_set_irq_inatomic()`, and IRQ-bypass hooks.

## Control Flow

Assigning an irqfd validates interrupt-controller readiness and arch permission, gets the eventfd, optionally creates or joins a resampler for the GSI, initializes cached routing, and registers a priority waitqueue callback by polling the eventfd. If an event was already pending, it schedules injection work. When IRQ bypass is available, it registers an `irq_bypass_consumer` keyed by the same eventfd.

The waitqueue callback consumes eventfd counts on `EPOLLIN`, snapshots the cached routing entry under a seqcount, and attempts in-atomic interrupt injection. If the route is inactive or the architecture returns `-EWOULDBLOCK`, it schedules work to inject from process context. On `EPOLLHUP`, it deactivates the irqfd under `irqfds.lock` and queues cleanup.

Cleanup removes the waitqueue entry, flushes outstanding injection work, tears down resampler state, unregisters IRQ bypass, drops eventfd references, and frees the irqfd. VM release deactivates all remaining irqfds and flushes the cleanup workqueue.

ioeventfd assignment validates length, flags, address overflow, and datamatch constraints, then registers an embedded I/O device on the selected KVM bus. Writes to the exact configured address and matching data signal the eventfd. Zero-length MMIO registrations are mirrored onto `KVM_FAST_MMIO_BUS` for fast lookup. Deassign removes matching devices and drops references.

## Dependencies

- Eventfd APIs provide signaling and waitqueue integration.
- KVM IRQ routing in `irqchip.c` supplies GSI mapping and interrupt injection.
- KVM I/O bus registration in `kvm_main.c` supplies ioeventfd dispatch.
- SRCU protects irq routing, ack notifiers, and resampler lists.
- `linux/irqbypass.h` provides optional IRQ bypass producer/consumer integration.
- Workqueues defer irqfd cleanup and fallback injection.

## Integration Points

- `kvm_main.c` exposes `KVM_IRQFD` and `KVM_IOEVENTFD` VM ioctls that enter this file.
- `kvm_eventfd_init()` initializes per-VM irqfd/ioeventfd lists during VM creation.
- `kvm_irq_routing_update()` is called after routing table replacement to refresh irqfd cached routes and notify IRQ-bypass architecture code.
- Ack notifier APIs are used by resamplers and in-kernel irqchips.
- I/O buses use `ioeventfd_write()` as a `struct kvm_io_device` operation.

## Risks

- irqfd lifetime is race-prone: waitqueue callbacks, workqueue cleanup, routing updates, and eventfd close can overlap.
- Locking rules are strict. The `EPOLLIN` wakeup path must not take `irqfds.lock`, while `EPOLLHUP` may take it because registration holds an eventfd reference.
- Cached route seqcount use must stay synchronized with `irqfds.lock`; multi-entry routes intentionally force slow workqueue injection.
- Resampler teardown must deassert the shared source only once per GSI and synchronize SRCU before freeing shared state.
- The source snapshot contains duplicated comment/text and a duplicated `kvm_irq_map_chip_pin()` assignment in `kvm_notify_acked_irq()`, which is behaviorally redundant but worth noting for cleanup.
- ioeventfd collision detection must prevent overlapping wildcard/datamatch registrations that would make delivery ambiguous.

## Test/Build Signals

- Build requires `CONFIG_HAVE_KVM_IRQCHIP` for irqfd support; ioeventfd support is unconditional in this file.
- `kvm_irqfd_init()` fails with `-ENOMEM` if the cleanup workqueue cannot be allocated.
- Functional tests should cover irqfd assign/deassign, eventfd close/HUP, pending-event assign, resample ack, routing changes, IRQ bypass registration failures, ioeventfd datamatch/wildcard delivery, collision rejection, and zero-length fast-MMIO mirroring.
- Tracepoints in IRQ injection and ack paths help observe interrupt delivery.
