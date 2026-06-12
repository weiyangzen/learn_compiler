# Research: sources/linux/virt/lib/irqbypass.c

## Purpose

`irqbypass.c` implements the common IRQ bypass manager. It matches interrupt producers and consumers by their shared `eventfd_ctx`, connects compatible pairs, and disconnects them when either side unregisters. The facility supports virtualization interrupt acceleration where device interrupts can bypass normal host interrupt delivery and be injected or forwarded directly to guests.

## Important APIs/Data Structures

- Global registries:
  - `producers`: xarray keyed by the `eventfd_ctx` pointer value.
  - `consumers`: xarray keyed by the same value.
  - `lock`: mutex serializing registry mutation and connect/disconnect callbacks.
- Public APIs:
  - `irq_bypass_register_producer()`
  - `irq_bypass_unregister_producer()`
  - `irq_bypass_register_consumer()`
  - `irq_bypass_unregister_consumer()`
- Key structures come from `<linux/irqbypass.h>`:
  - `struct irq_bypass_producer` with `eventfd`, `irq`, optional `stop`, `start`, `add_consumer`, `del_consumer`, and backpointer `consumer`.
  - `struct irq_bypass_consumer` with required `add_producer`/`del_producer`, optional `stop`/`start`, and backpointer `producer`.

## Control Flow

Registration inserts the producer or consumer into its xarray under the `eventfd` key. If the opposite side already exists at that key, `__connect()` stops both sides, calls the producer's optional `add_consumer()`, then the consumer's required `add_producer()`. If the consumer add fails, the producer add is rolled back through `del_consumer()`. Both sides are restarted and backpointers are established only after successful connection.

Unregistration first checks whether the object was successfully registered. If connected, `__disconnect()` stops both sides, calls `cons->del_producer()` and optional `prod->del_consumer()`, restarts both sides, and clears both backpointers. The object is then erased from the matching xarray and its `eventfd` is set to `NULL`.

## Dependencies

- `<linux/irqbypass.h>` defines producer/consumer contracts.
- `<linux/eventfd.h>` is indirectly relevant through the stored `eventfd_ctx`.
- XArray APIs (`xa_insert`, `xa_load`, `xa_erase`) provide keyed registries.
- Mutex and module infrastructure provide serialization and exported GPL symbols.

## Integration Points

- KVM irqfd consumers can register for hardware IRQ bypass.
- VFIO or interrupt-remapping producers can register the physical IRQ side.
- Matching by eventfd lets independent subsystems rendezvous without direct references.
- Stop/start callbacks give architecture-specific code a quiescent window to modify interrupt routing.

## Risks

- Callback ordering is critical. A failed half-connect must roll back producer state before either side is exposed as connected.
- The global mutex protects registry and backpointers, but callbacks must not call back into the manager in ways that deadlock on `lock`.
- The xarray key is the raw `eventfd_ctx` pointer, so both sides must hold valid references for their registration lifetime.
- Consumers without `add_producer` or `del_producer` are rejected; producers may omit the symmetric callbacks, so disconnect paths must tolerate optional producer hooks.

## Test/Build Signals

- `WARN_ON_ONCE()` catches double registration and unexpected xarray erase results.
- Unit or integration coverage should exercise producer-first, consumer-first, duplicate registration, failed callback rollback, and unregister-without-success paths.
- Build coverage requires `CONFIG_IRQ_BYPASS_MANAGER` and symbol users to agree on module/built-in linkage.
