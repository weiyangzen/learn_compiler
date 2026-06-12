# Research: sources/linux/drivers/infiniband/hw/usnic/usnic_common_pkt_hdr.h

## Purpose
This header defines protocol constants used when constructing usNIC-specific packet filters.

## Important APIs/Data Structures
It provides `USNIC_ROCE_GRH_VER`, `USNIC_PROTO_VER`, and `USNIC_ROCE_GRH_VER_SHIFT`. These are combined into the protocol-version field of usNIC filters.

## Control Flow
There is no direct control flow. The constants are consumed by inline filter initialization code.

## Dependencies
The file has no includes and no type dependencies. It is included by forwarding headers and source files.

## Integration Points
`usnic_fwd_init_usnic_filter` in `usnic_fwd.h` uses these constants with `ETH_P_IBOE` and enic filter fields to match custom RoCE/usNIC traffic by protocol version and usNIC ID.

## Risks
Changing these constants changes which packets firmware filters match. A mismatch with userspace, firmware, or wire-format expectations would cause QP groups to be created but receive no traffic.

## Test/Build Signals
Build signal is successful inclusion from forwarding code. Runtime signal is successful custom RoCE flow creation and traffic steering through filters created by `CMD_ADD_FILTER`.
