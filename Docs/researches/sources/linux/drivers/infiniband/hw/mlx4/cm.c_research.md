# Research: sources/linux/drivers/infiniband/hw/mlx4/cm.c

## Purpose
This file implements SR-IOV connection-manager paravirtualization for mlx4. It rewrites CM IDs between slave-visible IDs and physical/master IDs, routes incoming CM MADs to the right slave, and cleans stale mappings asynchronously.

## Important APIs/data structures
- `struct id_map_entry` maps `(slave_id, slave CM ID)` to a physical virtual CM ID and participates in an rbtree, xarray, list, and delayed cleanup work.
- `struct rej_tmout_entry` tracks timeout REJ routing by remote physical CM ID.
- `mlx4_ib_multiplex_cm_handler()` rewrites outgoing slave CM MADs to physical IDs.
- `mlx4_ib_demux_cm_handler()` finds the target slave and rewrites incoming MADs back to slave IDs.
- `mlx4_ib_cm_paravirt_init()`, `mlx4_ib_cm_paravirt_clean()`, `mlx4_ib_cm_init()`, and `mlx4_ib_cm_destroy()` initialize/cleanup maps and workqueue state.

## Control flow
Outgoing REQ/REP/MRA/SIDR_REQ and timeout REJ messages allocate or reuse an ID mapping, then replace the local communication ID with a physical ID. DREQ schedules delayed cleanup. Incoming REQ/SIDR_REQ messages choose a slave by matching the request SGID and record timeout-REJ routing. Other incoming messages look up the remote physical CM ID, replace it with the slave CM ID, and schedule cleanup for DREQ or REJ. Cleanup cancels delayed works, removes entries from rbtree/xarray/list databases, and frees memory.

## Dependencies
The file depends on RDMA CM MAD formats, mlx4 SR-IOV state, GID-to-slave lookup, Linux rbtree, xarray, delayed work, spinlocks, and a global `mlx4_ib_cm` workqueue.

## Integration points
MAD processing paths call the multiplex and demux handlers when CM MADs cross PF/VF boundaries. Per-device SR-IOV initialization calls paravirt init/clean, while module init/destroy creates the shared CM workqueue.

## Risks
CM ID rewriting is protocol-sensitive and has special cases for SIDR_REQ/SIDR_REP and timeout REJ. The code uses both an rbtree and xarray for the same mapping, so cleanup must erase from both. Timeout REJ routing is best-effort; allocation failure still lets the REQ pass to the slave but may make later timeout REJ demux fail.

## Test/build signals
Build requires RDMA CM definitions and mlx4 SR-IOV helpers. Runtime signals include successful CM connection setup through VFs, timeout REJ routing to the originating slave, delayed cleanup after DREQ/REJ, and empty xarrays after paravirt cleanup.
