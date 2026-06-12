# Research: sources/linux/drivers/infiniband/core/rdma_core.h

## Purpose

`rdma_core.h` is the private uverbs core header that declares object lifetime helpers and defines the runtime uverbs API dispatch model. It connects uverbs file/object management, ioctl/write method descriptions, and API lookup helpers used by command execution code.

## Important APIs/Data Structures

- `struct uverbs_api_ioctl_method` describes ioctl handlers, mandatory attribute bitmaps, bundle size, stack allocation hints, driver-method flags, udata presence, and destroy keys.
- `struct uverbs_api_write_method` describes legacy write command handlers and request/response sizing.
- `struct uverbs_api_attr` wraps a `uverbs_attr_spec`.
- `struct uverbs_api` owns the radix tree keyed by uAPI ids, driver id, write-method tables, and a not-supported method placeholder.
- `uapi_get_object()` and `uapi_get_method()` are inline lookup helpers for object and write command dispatch.
- Prototypes cover uobject allocation/finalization, ufile IDR setup/release, API allocation/destruction/disassociation, mmap disassociation, and udata helpers.

## Control Flow

Callers look up an object definition with `uapi_get_object()`, then pass it into object access helpers implemented in `rdma_core.c`. Write command dispatch uses `uapi_get_method()`, which validates command flag bits, selects normal or extended command tables, and returns `-EOPNOTSUPP` when an index is outside the table. API setup and teardown are delegated to functions declared here and implemented in surrounding uverbs core code.

## Dependencies

- Kernel containers: `radix_tree_root`, `idr`, and `mutex`.
- Uverbs public and private types from `<rdma/uverbs_types.h>`, `<rdma/uverbs_ioctl.h>`, and `<rdma/ib_verbs.h>`.
- UAPI command flag constants such as `IB_USER_VERBS_CMD_FLAG_EXTENDED` and `IB_USER_VERBS_CMD_COMMAND_MASK`.

## Integration Points

The header is included by uverbs object-management and command-dispatch sources. It exports object-definition declarations for uverbs object groups such as CQ, QP, MR, SRQ, WQ, counters, device memory, DMA handles, and the write interface. The APIs declared here are the internal contract used by ioctl parsing, legacy write command handling, and ufile teardown.

## Risks

- The radix tree stores multiple runtime pointer types keyed by encoded ids, so mismatched key construction would route commands to the wrong object or method.
- `UVERBS_IDR_ANY_OBJECT` intentionally maps to `ERR_PTR(-ENOMSG)`, which lookup code must interpret specially.
- Method table bounds and command flag validation are the first line of defense for legacy write commands.
- Bundle sizing and `has_udata` flags must match generated method definitions or handlers may read malformed attribute state.

## Test/Build Signals

- Compile-time signals come from all uverbs command files using these declarations consistently.
- Runtime dispatch tests should cover normal write commands, extended write commands, unsupported command ids, and invalid flag bits.
- Object lookup tests should cover exact object ids and `UVERBS_IDR_ANY_OBJECT` destroy-style paths.
- API disassociation tests should verify command dispatch fails after device removal except for permitted destroy paths.
