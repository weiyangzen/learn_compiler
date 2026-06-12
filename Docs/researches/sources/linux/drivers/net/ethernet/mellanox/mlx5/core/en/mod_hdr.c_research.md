# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/mod_hdr.c

## Purpose
Provides modify-header action storage and deduplication for mlx5e TC offloads. It builds action arrays, caches equivalent firmware modify-header objects, and reference-counts shared handles.

## Important APIs/Data Structures
`struct mod_hdr_key` describes action count and bytes. `struct mlx5e_mod_hdr_handle` stores the hash node, copied key bytes, firmware `mlx5_modify_hdr`, refcount, completion for in-flight allocation, and completion result. Public functions allocate/deallocate action buffers, attach/detach cached firmware headers, initialize/destroy tables, and expose the firmware handle.

## Control Flow
`mlx5e_mod_hdr_attach()` hashes action bytes, looks up an existing handle under table lock, waits for its completion if another thread is still allocating firmware resources, and reuses it on success. If absent, it allocates a handle with an embedded action copy, inserts it before firmware allocation, then completes waiters with success or failure. Detach decrements the refcount, removes the hash entry on last reference, deallocates firmware state when created, and frees the handle.

## Dependencies
Uses Linux `jhash`, hashtable, mutex, refcount, completions, and mlx5 modify-header firmware APIs. Includes `mod_hdr.h`.

## Integration Points
TC flower action parsing builds `mlx5e_tc_mod_hdr_acts` arrays and attaches them to flow rules. Namespace selection in the header maps FDB offload versus NIC RX offload capability limits.

## Risks
The cache inserts a handle before firmware allocation completes, so completion handling is required to prevent duplicate allocations and to propagate errors. Action buffer growth must respect firmware max actions and static-array ownership. `mlx5e_mod_hdr_tbl_destroy()` only warns on leaked entries.

## Test/Build Signals
Tests should cover identical action deduplication, concurrent attach to the same key, firmware allocation failure, refcounted detach, and growth from static to dynamic action storage. Build errors usually involve mlx5 modify-header or flow namespace API changes.
