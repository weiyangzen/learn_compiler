# Research: sources/linux/net/rds/rdma.c

## Purpose
`rdma.c` implements core RDS RDMA memory registration, memory-region key lifetime, RDMA and atomic control-message parsing, page pinning, and operation cleanup independent of a concrete transport.

## Important APIs/Data Structures
Important APIs include `rds_get_mr`, `rds_get_mr_for_dest`, `rds_free_mr`, `rds_rdma_drop_keys`, `rds_rdma_unuse`, `rds_rdma_free_op`, `rds_atomic_free_op`, `rds_rdma_extra_size`, `rds_cmsg_rdma_args`, `rds_cmsg_rdma_dest`, `rds_cmsg_rdma_map`, and `rds_cmsg_atomic`. Core structures are `struct rds_mr`, `struct rds_iovec`, `struct rds_iov_vector`, `struct rm_rdma_op`, and `struct rm_atomic_op`.

## Control Flow
MR registration validates socket binding, transport support, mlock permission, range overflow, page count, and max size. It pins pages when supported, builds an SG list, asks the transport for a private MR, creates an `<r_key, offset>` cookie, inserts the MR into the socket RB tree, and returns the cookie. Free/unuse paths remove MRs from the tree, sync transport memory if needed, and drop references. RDMA cmsg parsing precomputes SG space, pins local pages or creates an ODP MR, records remote key/address and notification state, and leaves transport posting to the send path. Atomic cmsg parsing validates operation type and 8-byte local alignment, pins one result page, and fills the atomic op.

## Dependencies
This file includes `rds.h` and depends on transport callbacks in `struct rds_transport`: `get_mr`, `free_mr`, `sync_mr`, and `flush_mrs`. It uses kernel page pinning, RB trees, scatterlists, user-copy helpers, and RDS message SG allocation.

## Integration Points
`message.c` calls RDMA/atomic free helpers during message purge. `recv.c` calls `rds_rdma_unuse` when an RDMA extension says a remote peer used an MR. `ib_rdma.c` supplies the IB implementation of MR callbacks; `ib_send.c` consumes the prepared RDMA/atomic ops.

## Risks
Pinned-page and MR refcount balance are the central risks, especially around error exits after partial pinning, ODP fallback, and use-once invalidation. The code mutates copied iovec entries while building SGs, so callers must not reuse those values after parsing. `rds_mr_tree_walk` assumes unique transport-provided keys; duplicate key handling is guarded by `BUG_ON`.

## Test/Build Signals
Test signals include MR get/free ioctls, RDMA read/write cmsgs, RDMA destination/map cmsgs, atomic masked and unmasked operations, ODP-capable and non-ODP systems, and socket teardown dropping all keys. Runtime failures should surface as `-EINVAL`, `-EMSGSIZE`, `-EOPNOTSUPP`, `-ENOTCONN`, or transport registration errors.
