# Research: sources/linux/drivers/net/ethernet/qlogic/qed/qed_ooo.c

## Purpose
`qed_ooo.c` manages out-of-order TCP receive buffers for storage and iWARP-related personalities. It tracks per-connection ordered groups of out-of-order buffers, reusable isle objects, ready/free buffer lists, and a ring of OOO completion history entries.

## Important APIs/Data Structures
- `qed_ooo_alloc()`, `qed_ooo_setup()`, and `qed_ooo_free()` allocate, reset, and free `struct qed_ooo_info`.
- `qed_ooo_release_connection_isles()` and `qed_ooo_release_all_isles()` return isle-contained buffers to the free list.
- `qed_ooo_put_free_buffer()`, `qed_ooo_get_free_buffer()`, `qed_ooo_put_ready_buffer()`, and `qed_ooo_get_ready_buffer()` move buffers between free and ready lists.
- `qed_ooo_add_new_isle()`, `qed_ooo_add_new_buffer()`, `qed_ooo_delete_isles()`, and `qed_ooo_join_isles()` update per-CID OOO isle chains.
- Internal lookup helpers map a CID to an archipelago array index using `cid_base`.

## Control Flow
Allocation chooses the protocol from personality, sizes the archipelago array from context-manager CID counts, creates `QED_MAX_NUM_ISLES + max_num_archipelagos` reusable isles, initializes one archipelago per CID, and allocates completion history storage. At runtime, firmware events can save history, allocate a free buffer, create a new isle for a CID, append/prepend buffers to an isle, delete ranges of isles, or join adjacent isles. Reset and free paths splice all isle buffers back to the free list and release coherent DMA buffers that were already registered on the free list.

## Dependencies
The module depends on QED personality state, context-manager CID count/start helpers, LL2/iSCSI/NVMeTCP/iWARP protocol definitions, Linux list APIs, DMA coherent free APIs, and the OOO opaque CQE type from firmware headers.

## Integration Points
`p_hwfn->p_ooo_info` is consumed by protocol receive paths outside this file. OOO allocation supports `QED_PCI_ISCSI`, `QED_PCI_NVMETCP`, `QED_PCI_ETH_RDMA`, and `QED_PCI_ETH_IWARP`, mapping storage to `PROTOCOLID_TCP_ULP` and RDMA/iWARP to `PROTOCOLID_IWARP`.

## Risks
The module manipulates shared lists without internal locking, so callers must serialize OOO state access. CID-to-array indexing assumes `cid >= cid_base` after masking to 16 bits; invalid CIDs are rejected only after unsigned subtraction and range check. Freeing assumes all DMA buffers reside on `free_buffers_list`; buffers still owned elsewhere at teardown would leak or avoid `dma_free_coherent()`.

## Test/Build Signals
Build coverage requires `CONFIG_QED_OOO` for real functions and disabled-config stubs for fallback. Runtime signals include successful allocation for supported personalities, correct ready/free buffer transitions, isle counters tracking add/delete/join operations, and empty active isle lists after setup/free.
