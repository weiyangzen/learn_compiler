# Research: sources/linux/drivers/net/ethernet/pensando/ionic/ionic_api.h

## Purpose
`ionic_api.h` exposes the limited Ionic Ethernet-driver API needed by sibling components, especially auxiliary RDMA integration and shared admin/interrupt/CMB services.

## Important APIs/Data Structures
`struct ionic_aux_dev` wraps an `auxiliary_device` with its owning `ionic_lif` and an ID. `struct ionic_admin_ctx` combines a completion, one 64-byte admin command, and one 16-byte admin completion. `struct ionic_intr_info` stores driver interrupt metadata: name, rearm count, interrupt index, Linux IRQ vector, hardware coalesce value, affinity mask, and IRQ affinity notifier.

Exported/prototyped APIs include `ionic_adminq_post_wait()`, `ionic_error_to_errno()`, `ionic_request_rdma_reset()`, `ionic_intr_alloc()`, `ionic_intr_free()`, `ionic_get_cmb()`, and `ionic_put_cmb()`.

## Control Flow
Admin clients allocate/fill `ionic_admin_ctx`, post it to the Ethernet admin queue, and wait for completion. RDMA or auxiliary users can request LIF reset through `ionic_request_rdma_reset()`. Queue users reserve interrupts with `ionic_intr_alloc()` and release them with `ionic_intr_free()`. CMB users reserve/release controller-memory pages with `ionic_get_cmb()` and `ionic_put_cmb()`.

## Dependencies
The header depends on Linux auxiliary bus support and Ionic firmware/register ABI headers `ionic_if.h` and `ionic_regs.h`. It references `struct ionic_lif`, whose full definition is provided elsewhere.

## Integration Points
`ionic_aux.c` allocates and registers `struct ionic_aux_dev`. `ionic_lif.c` implements interrupt allocation and admin queue operations. `ionic_dev.c` implements CMB allocation and exports the CMB helpers. RDMA auxiliary consumers can include this header to access reset and CMB services under the `"NET_IONIC"` export namespace.

## Risks
This is a cross-subsystem API boundary; structure and semantic changes can break auxiliary RDMA users. Admin contexts rely on firmware command/completion ABI sizes. Interrupt indices use `IONIC_INTR_INDEX_NOT_ASSIGNED` as a sentinel, so callers must initialize and free consistently. CMB allocation exposes physical addresses and page orders, requiring strict lifetime pairing.

## Test/Build Signals
Build signals include successful auxiliary-bus compilation and exported symbol namespace resolution. Runtime validation should cover RDMA auxiliary device creation, admin command completion, interrupt allocation/free reuse, CMB page allocation/zeroing/release, and reset requests reaching firmware without deadlocking `dev_cmd_lock`.
