# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/en/mapping.h

## Purpose
Declares the generic ID mapping interface used by mlx5e code to translate between compact hardware-visible IDs and driver-private data blobs.

## Important APIs/Data Structures
The header forward-declares opaque `struct mapping_ctx`. It declares add/remove/find operations plus context creation/destruction. `mapping_create_for_id()` exposes a shared-context lookup keyed by a GUID-like byte string, length, and type.

## Control Flow
Callers create a context with data size, maximum ID, and delayed-removal policy. They add data to obtain an ID, use the ID in hardware metadata, later find data by ID on receive/completion, and remove references when flows or objects are destroyed. Shared contexts are refcounted behind the API.

## Dependencies
The interface uses kernel integer and boolean types. Implementation depends on xarray, hashtable, RCU, and delayed work, but those details are hidden from consumers.

## Integration Points
Used by TC/eswitch metadata paths, including representor receive handling that maps CQE flow IDs back to TC metadata. The delayed-removal option is specifically meant for hardware races where packets can arrive after software deletes an ID.

## Risks
The API copies exactly `data_size` bytes, so callers must provide stable, fully initialized data objects. Delayed removal does not preserve semantic ownership; it only delays ID reuse. Missing removes leak mapping items and can exhaust `max_id`.

## Test/Build Signals
Header consumers should compile without needing implementation-private includes. Functional tests should verify duplicate data returns the same ID, unknown ID lookup returns `-ENOENT`, and delayed removal prevents immediate ID reuse.
