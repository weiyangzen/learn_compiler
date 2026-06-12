# Research: sources/linux/net/core/netdev-genl-gen.h

## Purpose

`netdev-genl-gen.h` is an auto-generated Generic Netlink header for the `netdev` family generated from `Documentation/netlink/specs/netdev.yaml`. It declares the generated policies, operation handlers, multicast group indexes, family object, and per-socket private lifecycle hooks used by the generated source and hand-written netdev netlink implementation.

## Important APIs/Data Structures

- Exported nested policies:
  - `netdev_lease_nl_policy`
  - `netdev_page_pool_info_nl_policy`
  - `netdev_queue_id_nl_policy`
- Declared command handlers include device get, page-pool get/stats, queue get/create, NAPI get/set, qstats dump, and DMA-BUF bind RX/TX operations.
- `enum { NETDEV_NLGRP_MGMT, NETDEV_NLGRP_PAGE_POOL }` names multicast group indexes.
- `extern struct genl_family netdev_nl_family` is the family registered by netdev netlink code.
- `netdev_nl_sock_priv_init()` and `netdev_nl_sock_priv_destroy()` initialize/destroy `struct netdev_nl_sock` private state.

## Control Flow

The header itself has no execution path. At build time it must stay synchronized with `netdev-genl-gen.c` and the YAML netlink spec. At runtime Generic Netlink dispatch uses the declared family and operation handlers to route user requests to the implementation functions declared here.

## Dependencies

It includes Generic Netlink and netlink core headers, `uapi/linux/netdev.h` for command and attribute IDs, and `net/netdev_netlink.h` for netdev-specific private types.

## Integration Points

The generated source includes this header to build the family operation table. Hand-written netdev netlink implementation files provide the declared `*_doit` and `*_dumpit` handlers. User space targets the uapi family name/version and attributes defined in the generated uapi header.

## Risks

The file explicitly says not to edit directly. Manual changes risk diverging from the YAML spec and `netdev-genl-gen.c`. Prototype mismatches will break builds, while policy or command drift can break user-space ABI expectations.

## Test/Build Signals

Build signals include successful compilation of the generated source and all handler definitions. Regeneration is expected through `tools/net/ynl/ynl-regen.sh`. Runtime signals include Generic Netlink family registration and successful `netdev` family requests/dumps for device, queue, NAPI, qstats, page-pool, and DMA-BUF operations enabled by the kernel configuration.
