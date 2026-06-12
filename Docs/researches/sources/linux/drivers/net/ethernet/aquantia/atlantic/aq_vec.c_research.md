# Research: sources/linux/drivers/net/ethernet/aquantia/atlantic/aq_vec.c

## Purpose
`aq_vec.c` implements a vector abstraction that binds an IRQ/NAPI context to one TX/RX ring pair per traffic class. It allocates rings, initializes hardware ring state, runs NAPI polling, starts/stops rings, handles IRQs, and exports per-vector software stats.

## Important APIs/Data Structures
- Private `struct aq_vec_s` stores hardware ops, hardware state, owning NIC, TX/RX ring counts, affinity/ring parameters, NAPI object, and `[TC][TX/RX]` ring array.
- `aq_vec_alloc()` allocates the vector, sets CPU affinity metadata, and adds NAPI.
- `aq_vec_ring_alloc()` allocates TX/RX rings for each configured TC and registers XDP RXQ info.
- `aq_vec_init()`, `aq_vec_start()`, `aq_vec_stop()`, `aq_vec_deinit()`, `aq_vec_ring_free()`, and `aq_vec_free()` manage lifecycle.
- `aq_vec_poll()` is the core NAPI poll function.
- `aq_vec_isr()` and `aq_vec_isr_legacy()` schedule NAPI for MSI-X/MSI or shared INTx paths.

## Control Flow
Allocation creates an empty vector and registers NAPI with the netdev. Ring allocation loops over traffic classes, computes hardware ring IDs with `AQ_NIC_CFG_TCVEC2RING()`, allocates TX, stores TX ring lookup in the NIC, registers XDP RXQ info, and allocates RX. Initialization resets software ring state, calls hardware TX/RX init, fills RX buffers, and posts them to hardware. Start enables hardware rings and NAPI.

NAPI polling iterates traffic classes, updates TX head, cleans completed TX descriptors, refreshes queue state, receives RX descriptors from hardware, cleans RX packets up to budget, refills RX pages, posts new tail pointers, and re-enables the IRQ if the budget was not exhausted. Legacy IRQs read an interrupt mask before scheduling NAPI.

## Dependencies
It depends on local `aq_vec.h`, `aq_ring.c` APIs, `aq_nic.h` queue mapping, and `aq_hw_ops` methods for ring init/start/stop/fill/receive/head update/IRQ control. It uses Linux NAPI, IRQ, cpumask, netdevice, and XDP RXQ APIs.

## Integration Points
`aq_nic_ndev_register()` allocates vectors, `aq_nic_init()` allocates/initializes rings through vectors, `aq_nic_start()` starts vectors and requests IRQs, and `aq_nic_stop()/deinit/free_vectors()` unwind them. `aq_pci_func_alloc_irq()` passes vector pointers to IRQ handlers. Stats are consumed by `aq_nic_get_stats()`.

## Risks
- NAPI budget is shared across all traffic classes on a vector; one busy ring can affect others.
- `was_tx_cleaned` forces budget exhaustion when TX cleanup cannot complete, influencing IRQ re-enable behavior.
- Ring allocation error paths must unregister XDP RXQ info and free partially allocated rings.
- Legacy INTx sharing depends on correct interrupt mask read/disable/enable behavior from hardware ops.

## Test/Build Signals
Runtime signals include NAPI polling under RX/TX load, IRQ affinity hints, queue restart behavior, XDP RXQ registration success, traffic-class ring allocation, and clean vector teardown after start failures. Build signals include consistency of private `aq_vec_s` use through opaque declarations in the header.
