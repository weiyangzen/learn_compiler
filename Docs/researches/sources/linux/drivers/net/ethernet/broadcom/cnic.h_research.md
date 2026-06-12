# Research: sources/linux/drivers/net/ethernet/broadcom/cnic.h

## Purpose

This header defines the private constants, queue geometry, resource containers, connection-context structures, hardware helper macros, and per-device private state used by the CNIC core implementation. It is the local contract between the CNIC implementation and the Broadcom/QLogic hardware/protocol definitions included by `cnic.c`.

## Important APIs/Data Structures

- Queue sizing and indexing macros define the kernel work queue and kernel completion queue layout: `KWQ_PAGE_CNT`, `KCQ_PAGE_CNT`, `KWQE_CNT`, `KCQE_CNT`, `MAX_KWQ_IDX`, `MAX_KCQ_IDX`, `KWQ_PG()`, `KWQ_IDX()`, `KCQ_PG()`, and `KCQ_IDX()`.
- BNX2 kernel queue context constants (`L5_KRNLQ_*`, `KRNLQ_*`, `KWQ_CID`, `KCQ_CID`, `BNX2_PG_CTX_MAP`, and `BNX2_ISCSI_CTX_MAP`) describe offsets and fields used when programming KWQ/KCQ contexts and page tables.
- `struct cnic_dma` represents a multi-page coherent DMA allocation plus an optional page table. It carries page count, virtual page pointers, DMA addresses, page-table size, page-table virtual address, and page-table DMA address.
- `struct cnic_id_tbl` is a bitmap-backed allocator. It records the start ID, maximum count, next search index, lock, and allocation bitmap used for CIDs and local TCP ports.
- `struct cnic_context` tracks one logical L5 connection slot. It stores the assigned hardware CID, its 16-byte-KWQE backing buffer, wait queue and wait condition for ramrod completion, timestamp, context flags, ULP protocol ID, and protocol-specific state such as `struct cnic_iscsi`.
- `struct cnic_iscsi` groups the per-iSCSI-connection DMA allocations for task arrays, R2T queues, and header queues.
- `struct kcq_info` describes one KCQ: DMA storage, page pointers, hardware producer pointer, software producer index, status-index pointer, doorbell address, and hardware-specific index callbacks.
- `struct cnic_uio_dev` owns the UIO-facing device, L2 ring allocation, L2 buffer allocation, PCI/device references, and global UIO list node.
- `struct cnic_local` is the central private state block. It contains ULP handles and flags, local flags, the parent `cnic_dev`, Ethernet-driver state, UIO state, L2 ring consumers, KWQ/KCQ state, status blocks, completion scratch storage, connection-manager tables, context/CID tables, hardware identity, shared-memory base, and the full hardware-specific method table.
- BNX2X helper macros encode context memory sizing, iSCSI/FCoE CID ranges, FCoE capability checks, shared-memory address helpers, hardware CID conversion, client queue-zone selection, and ramrod timeout values.

## Control Flow

- `cnic.c` includes this header after the public CNIC, BNX2, BNX2X, iSCSI, and FCoE headers, so these definitions assume those external types and constants are already visible.
- During resource allocation, `struct cnic_local` fields point to `struct cnic_dma` allocations for KWQ, KCQ, KWQE-16 data, global buffers, iSCSI per-connection buffers, and hardware contexts. The `setup_pgtbl` function pointer determines whether page-table entries are written in the BNX2 or BNX2X order.
- During queue setup, the KWQ/KCQ count and index macros map producer/consumer indices into page and element offsets. BNX2X-specific `BNX2X_NEXT_KCQE()` skips next-page chain entries, while generic KCQ helpers use function pointers in `struct kcq_info`.
- During ULP registration and runtime callbacks, `cnic_local.ulp_ops`, `ulp_handle`, and `ulp_flags` record registered upper-layer protocol state and whether initialization/start/callback activity is in progress.
- During connection setup, `ctx_tbl` indexes logical L5 CIDs, `cid_tbl` and `fcoe_cid_tbl` allocate hardware CIDs, `iscsi_tbl` supplies iSCSI DMA resource groups, and `kwq_16_data_info` supplies small DMA payload buffers for BNX2X ramrods.
- During interrupt service, `status_blk`, `bnx2x_def_status_blk`, `kcq1`, `kcq2`, `completed_kcq`, `ack_int`, and `arm_int` provide the state needed to drain completions and rearm chip-specific interrupt blocks.
- During UIO L2 ring operation, `udev`, `l2_rx_ring_size`, `l2_single_buf_size`, `rx_cons_ptr`, `tx_cons_ptr`, `rx_cons`, and `tx_cons` track the shared receive/transmit rings and notify userspace when indices change.

## Dependencies

- The header depends on CNIC interface types such as `struct cnic_dev`, `struct cnic_eth_dev`, `struct cnic_ulp_ops`, `struct cnic_sock`, and ULP constants like `MAX_CNIC_ULP_TYPE`, `CNIC_ULP_ISCSI`, and `CNIC_ULP_FCOE`.
- Queue element types `struct kwqe`, `struct kcqe`, `struct kwqe_16_data`, and protocol-specific KWQE/KCQE layouts are supplied by the included CNIC/protocol headers used by the implementation.
- Hardware and firmware types used in this header include BNX2 status blocks, BNX2X host status blocks, BNX2X shared-memory layouts, Ethernet RX/TX descriptors, iSCSI/FCoE context structures, and chip-test macros such as `CHIP_IS_E2()` and `NO_FCOE()`.
- Kernel primitives used directly in the structures include `spinlock_t`, `wait_queue_head_t`, `delayed_work`, `work_struct`, `atomic_t`, `dma_addr_t`, RCU pointer annotations, `list_head`, `uio_info`, and PCI device pointers.

## Integration Points

- `struct cnic_local` is the primary integration point between the generic CNIC core and hardware-specific paths. `init_bnx2_cnic()` and `init_bnx2x_cnic()` populate its method pointers so shared lifecycle code can call hardware-specific allocation, start, stop, interrupt, page-table, and close handlers.
- The ULP arrays in `cnic_local` integrate upper-layer protocol drivers with each CNIC device. They support iSCSI, FCoE, L4 connection-manager callbacks, and any other ULP slots defined by the public CNIC interface.
- The DMA containers integrate with hardware queue programming. `kwq_info`, `kcq1.dma`, `kcq2.dma`, `kwq_16_data_info`, `gbl_buf_info`, and per-iSCSI `cnic_dma` members are later converted into firmware page tables and physical addresses.
- `struct cnic_uio_dev` integrates with the kernel UIO subsystem by carrying both `uio_info` metadata and the DMA-backed L2 rings/buffers mapped to userspace.
- BNX2X CID and queue-zone macros integrate CNIC logical connection IDs with the hardware CID namespace, port/VN encoding, and client queue-zone selection used when building ramrods.

## Risks

- Queue geometry is tightly coupled to page size and element size. Incorrect `KWQE_CNT`, `KCQE_CNT`, page count, or next-page handling would corrupt queue indexing or overwrite chain entries.
- `cnic_id_tbl` assumes bitmap sizes and wrap behavior fit the ID range; callers must initialize `max` appropriately, especially because `cnic_alloc_new_id()` wraps with `(id + 1) & (max - 1)`.
- `struct cnic_local` carries many lifetimes at once: ULP callbacks, UIO mappings, DMA memory, IRQ status blocks, connection contexts, and hardware method pointers. Partial initialization or partial teardown can leave stale pointers if the implementation does not clear fields consistently.
- BNX2 and BNX2X page-table byte orders differ. The shared `struct cnic_dma` representation depends on the correct `setup_pgtbl` callback being assigned for the hardware class.
- `CNIC_SUPPORTS_FCOE(cp)` relies on a locally named `bp` expression in the calling scope despite taking `cp` as a macro parameter. This is compact but fragile because callers must have the expected `bp` variable in scope.
- Several BNX2X constants encode firmware limits and reserved CIDs. Changes in firmware HSI layout, FCoE/iSCSI maximums, or context memory size require synchronized updates here and in the implementation.

## Test/Build Signals

- Build signal: successful compilation verifies that all externally defined hardware, protocol, ULP, status-block, descriptor, UIO, PCI, and kernel primitive types used by this header are visible before or during inclusion.
- Queue-layout signal: KWQ/KCQ setup should produce valid page-table entries and wrap indices without touching next-page entries; KCQ service should advance `sw_prod_idx` correctly across page boundaries.
- Resource-lifecycle signal: allocation and teardown should leave `cnic_dma` members, `ctx_arr`, `ctx_tbl`, `iscsi_tbl`, and UIO ring pointers either valid for active hardware or cleared/freed after stop paths.
- Protocol-capability signal: BNX2X E2-plus devices with FCoE enabled should allocate and service `kcq2` and FCoE CID tables; unsupported devices should reject or skip FCoE paths.
- UIO signal: `struct cnic_uio_dev` should register with the expected UIO name, expose register/status/ring/buffer regions, and free coherent ring memory when no userspace handle remains.
