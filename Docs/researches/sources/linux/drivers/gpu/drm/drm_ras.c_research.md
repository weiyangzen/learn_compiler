# Research: sources/linux/drivers/gpu/drm/drm_ras.c

## Purpose

This file implements the DRM RAS node registry and Generic Netlink handlers for listing registered reliability nodes and querying their error counters. It is the runtime backing for the generated `drm_ras` netlink family operations.

## Important APIs/Data Structures

Registered nodes live in the global allocating xarray `drm_ras_xa`. Dump progress uses local `struct drm_ras_ctx` stored in `netlink_callback::ctx`. Driver-facing nodes are `struct drm_ras_node`, with fields such as `id`, `device_name`, `node_name`, `type`, `error_counter_range`, and `query_error_counter`.

Exported driver APIs are `drm_ras_node_register()` and `drm_ras_node_unregister()`. Netlink callbacks implemented here are `drm_ras_nl_list_nodes_dumpit()`, `drm_ras_nl_get_error_counter_dumpit()`, and `drm_ras_nl_get_error_counter_doit()`.

## Control Flow

Node registration validates names, supported node type, error-counter range, and callback presence, then allocates a 32-bit xarray ID. Listing nodes iterates from the saved restart ID and appends node ID, device name, node name, and type into multipart Generic Netlink replies.

Error-counter lookup loads the node by ID, checks range bounds, and delegates to the driver's `query_error_counter` callback. Dumping all counters iterates the configured range, skips `-ENOENT` from non-contiguous driver IDs, and serializes ID, name, and value. Single-counter query builds a reply skb and sends it with `genlmsg_reply()`.

## Dependencies

The implementation depends on Linux xarray allocation, Generic Netlink message helpers, netlink attributes from `uapi/drm/drm_ras.h`, and declarations in `drm_ras_nl.h` and `drm/drm_ras.h`.

## Integration Points

DRM drivers register RAS nodes through the exported register function. The generated netlink ops in `drm_ras_nl.c` call the dump/doit handlers here. Family registration is handled separately by `drm_ras_genl_family.c`.

## Risks

The global xarray is accessed without explicit per-node lifetime locking in this file, so driver unregister ordering must prevent callbacks from racing live netlink queries. `doit_reply_value()` returns directly on lookup failure after allocating and starting a message, so changes should audit message cleanup carefully. Drivers must use `-ENOENT` consistently for sparse counters during dumps.

## Test/Build Signals

Build signals include availability of DRM RAS UAPI enums and exported node register symbols. Runtime tests should register sample nodes, list them through Generic Netlink, query valid counters, query sparse counters, test out-of-range IDs, and unregister nodes before subsequent list/query attempts.
