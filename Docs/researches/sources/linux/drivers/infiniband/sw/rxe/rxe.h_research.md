# Research: sources/linux/drivers/infiniband/sw/rxe/rxe.h

## Purpose
`rxe.h` is the main internal RXE header. It gathers RDMA, networking, opcode, header, parameter, verbs, and local declarations, defines the user ABI version, and provides debugging/logging helpers.

## Important APIs/Data Structures
It defines `RXE_UVERBS_ABI_VERSION`, `RXE_ROCE_V2_SPORT`, logging macros (`rxe_dbg_*`, `rxe_err_*`, `rxe_info_*`), device helpers such as `rxe_get_dev_from_net`, and prototypes for `rxe_set_mtu`, `rxe_add`, `rxe_rcv`, port state helpers, and global `rxe_wq`.

## Control Flow
The only executable logic is inline `rxe_get_dev_from_net`, which looks up an RDMA RXE device by netdev and returns the containing `struct rxe_dev` with a reference held by the caller.

## Dependencies
It depends on Linux skbuff support, RDMA verbs/user verbs/cache/address headers, RXE net/opcode/header/param/verbs/local headers, and RDMA driver lookup infrastructure.

## Integration Points
Nearly every RXE implementation file includes this header. The logging macros centralize formatted diagnostics by object type. The ABI version must match userspace provider expectations.

## Risks
Because it is a broad umbrella header, include changes can have large rebuild impact. Logging macros dereference object/device pointers, so callers must only use them with valid RXE objects. The device lookup helper requires callers to balance the referenced IB device with `ib_device_put`.

## Test/Build Signals
Successful RXE compilation validates include coverage. Runtime diagnostics, device lookup paths, and user verbs ABI negotiation validate the header-level contracts indirectly.
