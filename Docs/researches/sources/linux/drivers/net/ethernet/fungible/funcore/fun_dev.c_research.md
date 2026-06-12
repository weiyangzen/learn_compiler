# Research: sources/linux/drivers/net/ethernet/fungible/funcore/fun_dev.c

## Purpose
Implements common PCI-function services for Fungible devices: BAR mapping, DMA mask setup, NVMe-like controller enable/disable, admin queue creation, synchronous/asynchronous admin command submission, device resource queries/destruction/binding, MSI-X vector management, service work scheduling, and device teardown.

## Important APIs/Data Structures
- `struct fun_cmd_ctx` tracks an admin command callback, callback data, and CPU/tag ownership.
- `struct fun_sync_cmd_ctx` wraps completion-based synchronous admin command state.
- `fun_dev_enable()` and `fun_dev_disable()` are the public lifecycle entry points.
- `fun_submit_admin_cmd()` and `fun_submit_admin_sync_cmd()` issue asynchronous and blocking admin commands.
- `fun_get_res_count()`, `fun_res_destroy()`, `fun_bind()`, `fun_reserve_irqs()`, `fun_release_irqs()`, and service-task helpers are exported for consumers.

## Control Flow
`fun_dev_enable()` maps BAR0, configures DMA, enables PCI memory access, sanitizes the controller so `CC.EN` and `CSTS.RDY` agree, initializes doorbell metadata, allocates MSI-X vectors, reserves vector 0 for the admin queue, creates and enables the admin queue, queries resource limits, saves PCI state, and stores driver data. Admin queue setup allocates `struct fun_queue`, command contexts, an sbitmap tag allocator, IRQ, queue doorbells, and optional receive queue buffers before enabling the controller. Command submission allocates a tag, copies the request into the SQ under lock, rings the SQ doorbell, and completes through CQ callbacks. Sync commands wait for completion or abandon callback data on timeout and suppress further commands if the admin queue appears stopped. Disable destroys firmware upgrade resources, disables the admin queue/controller, frees IRQ state, disables PCI, and unmaps BARs.

## Dependencies
Uses Linux PCI/MSI-X, DMA mask, MMIO, NVMe register macros, sbitmap queues, completions, workqueues, bitmaps, wait queues, and local `fun_queue.h`, `fun_dev.h`, and `fun_hci.h` admin-command definitions.

## Integration Points
The Ethernet driver embeds `struct fun_dev` in `struct fun_ethdev` and calls these services for PCI enablement, queue/resource setup, admin commands, and interrupt allocation. Queue creation is delegated to `fun_queue.c`; admin completions are consumed through its CQ callback mechanism.

## Risks
This source copy contains duplicated statements (`return 0;` in `fun_init_cmd_ctx()` and duplicated `cmd.req.common` initialization in `fun_get_res_count()`), which are source-quality/build-review signals. Admin timeouts suppress future commands and require upper layers to recover by resetting/disabling the function. Tag allocation can block uninterruptibly when `wait_ok` is true. IRQ manager correctness depends on all consumers releasing exactly the vectors they reserve.

## Test/Build Signals
Build should validate exported symbols and HCI initializer macros. Runtime signals include successful BAR mapping, 64-bit DMA mask setup, controller RDY transitions, admin queue IRQ firing, admin resource count queries returning sane queue counts, command timeout behavior, IRQ reserve/release accounting, service callback scheduling, and clean disable after partially failed enable paths.
