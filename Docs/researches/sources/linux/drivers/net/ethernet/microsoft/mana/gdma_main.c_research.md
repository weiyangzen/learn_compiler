# Research: sources/linux/drivers/net/ethernet/microsoft/mana/gdma_main.c

## Purpose
This file is the GDMA and PCI core for the Microsoft Azure Network Adapter driver. It initializes BAR/register access, MSI-X interrupt routing, HWC setup, device detection, GDMA queue and DMA-region management, PCI probe/remove/suspend/resume/shutdown, recovery service handling, debugfs root creation, and module registration.

## Important APIs/data structures
Important exported GDMA APIs include `mana_gd_send_request`, `mana_gd_wq_ring_doorbell`, `mana_gd_ring_cq`, `mana_gd_destroy_dma_region`, `mana_gd_create_mana_eq`, `mana_gd_create_mana_wq_cq`, `mana_gd_destroy_queue`, `mana_gd_post_work_request`, and `mana_gd_poll_cq`, most exported in the `NET_MANA` namespace.

Key structures used here include `struct gdma_context`, `struct gdma_dev`, `struct gdma_queue`, `struct gdma_mem_info`, `struct gdma_queue_spec`, `struct gdma_wqe_request`, `struct gdma_comp`, `struct gdma_irq_context`, and `struct gdma_resource`. Local recovery state is represented by `struct mana_dev_recovery` and the static `mana_dev_recovery_work` delayed-work container. The file also defines `mana_debugfs_root`.

## Control flow
Probe starts in `mana_gd_probe`: enable PCI, request regions, set DMA masks, allocate and attach `gdma_context`, map BAR0, initialize xarray/debugfs state, then call `mana_gd_setup`. `mana_gd_setup` initializes PF/VF register offsets, initializes the shared-memory channel, creates a service workqueue, allocates HWC IRQs, creates the hardware channel, verifies protocol/version capabilities, queries maximum resources, allocates remaining IRQs, and detects MANA/MANA_IB devices. After GDMA setup, probe calls Ethernet and RDMA probes and marks probe success.

Queue creation flows through coherent DMA allocation, optional GDMA DMA-region registration, queue structure initialization, and type-specific setup. EQs register IRQ context and can be created as hardware queues plus tested with generated EQ events. CQ setup initializes owner bits and callback context. SQ/RQ creation prepares queue memory and DMA region but leaves hardware-specific use to clients. WQ posting validates SGE/OOB sizes, writes WQE headers, wraps SGL data around the ring if necessary, advances `head`, and rings doorbells when requested.

Interrupt flow enters `mana_gd_intr`, walks EQs in the IRQ context under RCU, and calls `mana_gd_process_eq_events`. EQ processing validates owner bits, handles completions by CQ ID, completes test events, forwards HWC events to callbacks, or schedules recovery/service work for FPGA reconfig/reset events. CQ polling uses owner bits and read barriers before copying completion data.

Remove/shutdown/suspend flows tear down RDMA and Ethernet clients, destroy HWC, remove IRQs, clear debugfs, unmap BARs, and free context. Resume reruns GDMA setup then re-probes Ethernet and RDMA. Probe failures caused by timeout or protocol errors schedule delayed recovery.

## Dependencies
The file depends on Linux PCI, MSI/MSI-X, IRQ affinity, debugfs, module, DMA, xarray, workqueue, RCU, bitmap, and NUMA CPU-mask APIs. It includes MANA public headers for GDMA, Ethernet, HWC, shared-memory channel, RDMA service, and device constants. It calls into `hw_channel.c` through `mana_hwc_create_channel`, `mana_hwc_destroy_channel`, and `mana_hwc_send_request`.

## Integration points
This is the module and PCI-driver integration point: it declares the Microsoft MANA PF/VF PCI IDs, registers `mana_driver`, and provides module init/exit. It integrates with HWC for all firmware commands, with Ethernet and RDMA client probes through `mana_probe`, `mana_remove`, `mana_rdma_probe`, and `mana_rdma_remove`, and with other MANA objects through exported GDMA queue and completion helpers.

## Risks
Register offset validation, doorbell page sizing, and doorbell ID bounds are safety-critical because later MMIO writes derive addresses from BAR0 metadata. Queue owner-bit handling and memory barriers are correctness-critical for DMA rings. IRQ setup has separate static and dynamic MSI-X paths, so cleanup must match partially completed allocation. Recovery paths intentionally suppress or reduce HWC timeouts, which can mask repeated device failures if not observed at higher layers. Error paths that allocate DMA memory, DMA regions, IRQ contexts, debugfs entries, or xarray state must unwind in the right order.

## Test/build signals
Build signals include successful link of the aggregate `mana` module and namespace exports used by peer MANA objects. Runtime signals include PCI probe success, HWC creation, version verification, resource query success, EQ test completion, successful MANA device detection, IRQ registration, and clean suspend/resume/remove. Failure-path testing should cover invalid BAR/register values, insufficient MSI-X vectors, HWC command timeout, queue creation failure, DMA-region registration failure, and recovery scheduling.
