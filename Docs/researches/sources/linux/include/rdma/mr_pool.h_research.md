# Research: sources/linux/include/rdma/mr_pool.h

## Purpose
This header declares a small memory-region pool API for QP-associated MR reuse. It is intended to amortize MR allocation costs for paths that repeatedly need temporary MRs.

## Important APIs/Data Structures
The API surface is `ib_mr_pool_get`, `ib_mr_pool_put`, `ib_mr_pool_init`, and `ib_mr_pool_destroy`. Callers provide an `ib_qp`, a `list_head` that owns the pool, the pool size, MR type, maximum data SGE count, and maximum metadata SGE count.

## Control Flow
A user initializes a list-backed pool for a QP, gets MRs as needed, returns them to the list, and destroys the pool during QP cleanup. The implementation lives elsewhere; this header defines the contract.

## Dependencies
It depends on `rdma/ib_verbs.h` for QP, MR, MR type, and list types.

## Integration Points
RDMA read/write or storage transports can connect this pool to QP send paths that need fast registration or integrity MRs. It also interacts with QP lifetime because MRs are tracked against the owning QP.

## Risks
Pool ownership is external through a caller-provided list, so double put, leaked MR, or destruction while MRs are checked out can corrupt list state or leak hardware resources. The selected MR type and SGE limits must match the later mapping operations.

## Test/Build Signals
Signals include module builds using MR pools, pool init failure cleanup, get/put stress, QP teardown with non-empty pools, and workloads using fast-reg or integrity MRs under error paths.
