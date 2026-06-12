# Research: sources/linux/drivers/infiniband/sw/rxe/rxe_param.h

## Purpose
`rxe_param.h` centralizes default RXE device, port, and port-info limits. These constants seed RDMA device attributes, constrain object pools, and define protocol limits used by queues and state machines.

## Important APIs/Data Structures
- `rxe_mtu_int_to_enum()` converts integer MTU values into IB MTU enum values.
- `eth_mtu_int_to_enum()` subtracts RXE header overhead before converting an Ethernet MTU.
- `enum rxe_device_param` defines object maxima, index ranges, capabilities, SGE limits, atomic/read depths, multicast limits, inflight SKB thresholds, and task iteration limits.
- `enum rxe_port_param` and `enum rxe_port_info_param` define default port capabilities and link-facing attributes.

## Control Flow
The inline MTU helpers choose the largest supported IB MTU not exceeding the available size. The enum constants are consumed during device initialization, pool setup, QP/SRQ validation, requester throttling, and port query responses.

## Dependencies
This header depends on UAPI RXE definitions and RDMA core constants such as `IB_DEVICE_*`, `IB_PORT_*`, and MTU enum values. Some constants reference RXE internal structures like `struct rxe_send_wqe`.

## Integration Points
`rxe_pool.c` uses index and count limits. `rxe_qp.c`, `rxe_srq.c`, and `rxe_verbs.c` use capability limits for validation. `rxe_net.c` and port query paths rely on MTU conversion and port defaults. Requester flow control uses the inflight SKB and max-iteration constants.

## Risks
Changing defaults affects user-visible device capabilities and ABI behavior. Index ranges split MR and MW keys, so overlap can break rkey interpretation. Very high default object counts can stress xarray allocation and memory usage. MTU conversion depends on the RXE max header length being accurate.

## Test/Build Signals
Build signals include all consumers compiling with these constants. Runtime validation should query device and port attributes, create objects at and over limits, change netdevice MTU, and exercise rkey index decoding across MR/MW ranges.
