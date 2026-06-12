# Research: sources/linux/include/uapi/linux/blkdev.h

## Purpose
`blkdev.h` exposes a small UAPI command identifier for block-device `io_uring` command operations. In this subset, it defines the discard operation number used with `IORING_OP_URING_CMD`, distinct from ordinary ioctl dispatch.

## Important APIs/data structures
- `BLOCK_URING_CMD_DISCARD` is defined as `_IO(0x12, 0)`.
- The command reuses the block-device ioctl type code `0x12`, but the comment states it is in a different number space from ioctl commands.
- No structures are defined in this header.

## Control flow
The header is declarative. Expected flow:
- User space submits an `IORING_OP_URING_CMD` request against a block file.
- The command opcode identifies `BLOCK_URING_CMD_DISCARD`.
- Block-layer command handling interprets that request as a discard operation rather than routing it through the traditional ioctl path.

## Dependencies
- Includes `linux/ioctl.h` for `_IO`.
- Includes `linux/types.h`, although this header currently exposes no typed structure.
- Semantically depends on `io_uring` command infrastructure and block file operations.

## Integration points
- Integrates with `io_uring` through `IORING_OP_URING_CMD`.
- Integrates with block-device discard support in the kernel.
- Shares symbolic numbering style with block ioctls while remaining in a separate command namespace.

## Risks
- The reused `_IO(0x12, 0)` encoding can be misread as a traditional ioctl; callers must route it through `io_uring` command submission.
- Because no payload structure is declared here, request interpretation depends on the corresponding `io_uring` command ABI outside this header.
- Future additions must avoid conflating ioctl numbers and uring command numbers despite the shared type code.

## Test/build signals
- Header compile tests should verify standalone inclusion with `linux/ioctl.h`.
- `io_uring` smoke tests should submit block discard commands and confirm they do not require the ioctl path.
- ABI tests should assert the numeric value of `BLOCK_URING_CMD_DISCARD`.
- Negative tests should ensure unsupported block devices reject the command predictably.
