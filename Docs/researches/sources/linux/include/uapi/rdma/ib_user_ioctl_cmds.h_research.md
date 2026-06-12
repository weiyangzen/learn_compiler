# Research: sources/linux/include/uapi/rdma/ib_user_ioctl_cmds.h

## Purpose
Defines the common uverbs ioctl object, method, and attribute numeric namespace for core RDMA objects. It is the registry that maps ioctl commands to device, PD, MR, CQ, QP, SRQ, WQ, flow, counter, AH, RWQ indirection table, async-event, and GID-table operations.

## Important APIs/Data Structures
- `UVERBS_ID_NS_MASK` and `UVERBS_ID_NS_SHIFT` partition object/method/attribute IDs into core and driver namespaces.
- `enum uverbs_default_objects` assigns core object IDs.
- Per-object method enums and attribute enums define command schemas for create/destroy/query/modify operations across device, CQ, QP, SRQ, WQ, DM, DMAH, DMABUF, MR, counters, PD, MW, XRCD, AH, flow, async events, and GID queries.

## Control Flow
- The generic `RDMA_VERBS_IOCTL` header names an object and method; the IDs from this header tell the kernel how to parse the attached attribute array.
- Commands are attribute-driven rather than fixed structs, so each method's enum defines the accepted input/output handles, pointers, flags, and scalar values.

## Dependencies
- No external include is needed in this header; provider headers include it to allocate driver namespace IDs.
- Pairs with `rdma_user_ioctl_cmds.h` for the wire header and with `ib_user_ioctl_verbs.h` for typed flag/value definitions.

## Integration Points
- Central to the RDMA core ioctl ABI consumed by rdma-core providers and the kernel uverbs layer.
- Provider headers such as mlx5, bnxt_re, and efa use the namespace shift to add driver-specific objects and methods without colliding with core IDs.

## Risks
- The declarations are UAPI: field order, field size, padding, ioctl numbers, enum values, and namespace offsets are ABI and must not be changed casually.
- User space and kernel code may be built for different word sizes, so pointer-like values must stay in fixed-width or aligned integer fields where the header already uses that pattern.
- The numeric order is ABI; reordering enum entries changes the meaning of user-space commands.
- Namespace allocation mistakes can cause driver attributes to be parsed as core attributes or vice versa.

## Test/Build Signals
- Build signal is successful compilation of core and provider headers using shared IDs.
- Runtime signals are ioctl commands reaching the expected object/method handlers and mandatory attributes being recognized as intended.

