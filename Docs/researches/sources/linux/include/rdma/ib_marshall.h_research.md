# Research: sources/linux/include/rdma/ib_marshall.h

## Purpose
`ib_marshall.h` declares helpers that copy kernel RDMA structures into user ABI structures. It centralizes marshalling for QP attributes, address handle attributes, and SA path records.

## Important APIs/Data Structures
- `ib_copy_qp_attr_to_user()` copies `struct ib_qp_attr` into `struct ib_uverbs_qp_attr`.
- `ib_copy_ah_attr_to_user()` copies `struct rdma_ah_attr` into `struct ib_uverbs_ah_attr`.
- `ib_copy_path_rec_to_user()` copies `struct sa_path_rec` into `struct ib_user_path_rec`.

## Control Flow
Kernel uverbs or SA code obtains internal RDMA state and calls these helpers before returning data to user space. The helpers are declarations only here; implementations perform field-by-field ABI conversion.

## Dependencies
The header depends on kernel verbs, SA path records, and user ABI headers for verbs and SA structures.

## Integration Points
This is an ABI boundary between RDMA kernel objects and user-facing uverbs/user SA data. It supports query paths where internal structures differ from stable user layouts.

## Risks
Marshalling must preserve byte order, field widths, and ABI compatibility. Any new kernel-side field needs deliberate handling rather than assuming structure layout compatibility. User ABI headers are part of a stable contract.

## Test/Build Signals
Build signals are uverbs and SA code compiling against the prototypes. Runtime signals include correct user-visible QP/AH/path query results and ABI compatibility tests across 32-bit and 64-bit user space.
