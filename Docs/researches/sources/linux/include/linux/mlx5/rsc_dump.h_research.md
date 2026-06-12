# Research: sources/linux/include/linux/mlx5/rsc_dump.h

## Purpose

This header declares the mlx5 resource dump interface. It provides a way to request firmware or hardware diagnostic dumps for specific mlx5 resource segment types and retrieve the dump data page by page.

## Important APIs/Data Structures

- `enum mlx5_sgmt_type` enumerates dumpable segment/resource types, including hardware CQ/SQ/RQ contexts, full SRQ/CQ/EQ/QP contexts, send/receive/SRQ/CQ/EQ buffers, slices, RDB, PRM query resources, menu, and terminate markers. `MLX5_SGMT_TYPE_NUM` is kept last for bounds.
- `struct mlx5_rsc_key` selects the requested resource type and supplies indices, object counts, and expected size.
- `struct mlx5_rsc_dump_cmd` is an opaque command cursor/state object.
- `mlx5_rsc_dump_cmd_create()` starts a dump command for a device and key.
- `mlx5_rsc_dump_next()` retrieves the next dump page and output size.
- `mlx5_rsc_dump_cmd_destroy()` releases the command state.

## Control Flow

The API is cursor based. A caller creates a dump command from a resource key, repeatedly calls `mlx5_rsc_dump_next()` with a destination `struct page` until the implementation reports completion or an error, and finally destroys the command object. Segment type `MENU` can be used to discover supported dump options, while `TERMINATE` marks stream completion at the protocol level.

## Dependencies

The file includes `<linux/mlx5/driver.h>` for `struct mlx5_core_dev` and uses `struct page` from core memory management types. It depends on mlx5 command infrastructure in the implementation, though this header only exposes the interface.

## Integration Points

Resource dump is a diagnostic integration point for mlx5 debugfs, devlink health reporters, crash analysis, and support tooling. The key structure maps user or diagnostic requests to firmware segment selectors and object ranges.

## Risks

Resource indices and sizes must match firmware expectations; invalid keys can return errors or incomplete dumps. Callers must always destroy command cursors to avoid leaks. Page-buffer sizing and the returned `size` must be handled carefully to avoid reading stale data. Adding segment types requires keeping `MLX5_SGMT_TYPE_NUM` last.

## Test/Build Signals

Build coverage should verify visibility of mlx5 and page types. Runtime signals include menu dump success, representative context/buffer dump retrieval, pagination correctness across multiple `next` calls, invalid-key error handling, and cleanup on early failure.
