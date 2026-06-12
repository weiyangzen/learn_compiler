# Research: sources/linux/io_uring/splice.c

## Purpose
Implements io_uring `splice` and `tee` operations, including support for fixed input file descriptors and cleanup of fixed-resource references.

## Important APIs/Data Structures
`struct io_splice` stores output file, input/output offsets, length, input fd, flags, and optional fixed resource node. Public functions are `io_tee_prep`, `io_tee`, `io_splice_cleanup`, `io_splice_prep`, and `io_splice`.

## Control Flow
Common prep validates splice flags, records length and input fd, clears the resource node, and forces async execution. `tee` additionally rejects offsets. Issue obtains the input file either via normal fd lookup or fixed-file table lookup under the submit lock, then calls `do_tee` or `do_splice` with prepared offsets. Cleanup drops any fixed resource node acquired during issue.

## Dependencies
Depends on VFS splice APIs, fixed-file resource lookup from `rsrc.h`, normal file lookup from `filetable.h`, and core completion helpers.

## Integration Points
Dispatch uses the prep/issue pair for `IORING_OP_SPLICE` and `IORING_OP_TEE`. Fixed fd input integrates with registered files and request cleanup via `REQ_F_NEED_CLEANUP`.

## Risks
Fixed resource refs must be dropped exactly once. Offset validation differs between `tee` and `splice`; mixing them would expose invalid semantics. All paths are forced async because splice/tee can block.

## Test/Build Signals
Build covers splice prototypes and kernel `do_splice`/`do_tee` availability. Runtime signals include normal fd splice, fixed input fd splice, tee offset rejection, and cleanup after failed fixed lookup.
