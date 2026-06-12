# Research: sources/linux/drivers/net/ethernet/fungible/funcore/fun_dev.h

## Purpose
Defines the public core-device interface and state for Fungible PCI functions. It is the shared contract between the core implementation, queue helpers, and Ethernet driver.

## Important APIs/Data Structures
- Doorbell enum fields define queue index, interrupt coalescing, IRQ, and IRQ-arm bits.
- Callback typedefs cover async admin completions, admin events, and service-task work.
- `struct fun_dev` stores device pointer, BAR/doorbell mappings, admin queue state, command tag allocator, cached controller registers, queue limits, firmware handle, IRQ manager state, and service work.
- `struct fun_dev_params` describes admin queue sizes, minimum MSI-X count, and callbacks passed to `fun_dev_enable()`.
- Inline helpers `fun_db_addr()`, `fun_sq_db_addr()`, and `fun_cq_db_addr()` compute doorbell addresses.

## Control Flow
The header does not execute logic, but it defines the state transitions implemented in `fun_dev.c`: disabled device, mapped/enabled controller, admin queue enabled, commands active or suppressed, service task stopped/restarted, and disabled teardown.

## Dependencies
Includes Linux sbitmap, spinlock type, workqueue, and local `fun_hci.h` for admin operation and bind type enums. It forward-declares PCI and queue types to keep the interface focused.

## Integration Points
Included by `fun_dev.c`, `fun_queue.c`, and `funeth.h`. Consumers call lifecycle, admin-command, resource, IRQ-manager, and service-task functions through this header.

## Risks
`struct fun_dev` is embedded in higher-level objects, so layout and lifetime assumptions affect all consumers. Doorbell address calculation relies on `db_stride` derived from device CAP. Admin command suppression and tag ownership fields are shared between interrupt and issuer contexts, requiring the implementation's locking/atomic exchange discipline.

## Test/Build Signals
Build coverage comes from compiling both `funcore` objects and `funeth` against this header. Runtime validation includes correct doorbell writes for SQ/CQ IDs, admin command callbacks receiving matching tags, and IRQ reservation state surviving multiple queue create/destroy cycles.
