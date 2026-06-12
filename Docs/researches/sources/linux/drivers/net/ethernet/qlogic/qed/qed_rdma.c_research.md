# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_rdma.c

## Purpose
`qed_rdma.c` implements the common RDMA operations layer for QED. It allocates RDMA resources, starts/stops firmware, manages PD/DPI/CQ/QP/TID/SRQ/XRC IDs, delegates personality-specific work to RoCE or iWARP, and exports `struct qed_rdma_ops` to upper RDMA drivers.

## Important APIs/Data Structures
- `qed_get_rdma_ops()` exports `qed_rdma_ops_pass`.
- Bitmap helpers `qed_rdma_bmap_alloc()`, `qed_rdma_bmap_alloc_id()`, `qed_bmap_set_id()`, `qed_bmap_release_id()`, and `qed_bmap_test_id()` manage shared ID spaces under `p_rdma_info->lock`.
- Lifecycle functions include `qed_rdma_info_alloc()`, `qed_rdma_info_free()`, `qed_rdma_start()`, `qed_rdma_setup()`, `qed_rdma_start_fw()`, `qed_rdma_stop()`, and `qed_rdma_free()`.
- Resource operations cover users/DPI, PD, XRCD, CQ, QP, TID/MR, and SRQ creation, modification, query, and destruction.
- `qed_rdma_ops_pass` also forwards LL2 and iWARP connection/listen callbacks.

## Control Flow
RDMA initialization acquires a PTT, allocates common bitmaps and device/port structures, initializes device capabilities and port state, reserves the fixed lkey TID, initializes hardware through RoCE or iWARP hooks, performs personality-specific setup, then posts an RDMA function init ramrod with CNQ parameters. Runtime public ops allocate IDs from bitmaps, allocate dynamic ILT pages when needed, fill ramrods, and post SPQ commands. QP create stores common QP parameters, then delegates CID allocation and create behavior to iWARP or RoCE. Stop disables parser search and light L2 ethertype handling, calls personality stop, posts function close, and frees common resources.

## Dependencies
The file depends on QED context management, SPQ ramrods, LL2 ops, MCP/PTT access, interrupt/MSI-X state, register writes, PCI capability reads, RoCE and iWARP helpers, and public RDMA interface structures. It uses firmware constants from QED HSI and IRO headers.

## Integration Points
This is the main bridge between the QED core device and external RDMA protocol driver. It fills device info, exposes interrupt vectors and CNQ producer updates, maps doorbell/DPI addresses for users, forwards LL2 packet operations, and coordinates with RoCE/iWARP modules through personality checks.

## Risks
Resource accounting is bitmap-heavy; any missed release can block unload and is reported by checked bitmap frees. Several operations require lock discipline around bitmaps but also interact with dynamic ILT allocation and firmware ramrods outside the lock. `qed_rdma_set_int()` only supports MSI-X and fails other interrupt modes. Stop frees RDMA resources even after some close-path failures, so callers must not reuse RDMA handles after stop returns.

## Test/Build Signals
Build with `CONFIG_QED_RDMA` and both RoCE/iWARP personalities to validate all ops-table entries. Runtime tests should cover start/stop, device/port query, MSI-X negotiation, DPI add/remove, PD/XRCD allocate/free, CQ create/destroy, QP lifecycle through personality modules, MR register/deregister including NIG drain retry, and SRQ/XRC SRQ create/modify/destroy.
