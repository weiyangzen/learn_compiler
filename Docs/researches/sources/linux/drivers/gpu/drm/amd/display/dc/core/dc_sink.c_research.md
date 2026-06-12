# Research: sources/linux/drivers/gpu/drm/amd/display/dc/core/dc_sink.c

## Purpose

`dc_sink.c` owns the small lifetime wrapper for `struct dc_sink`, the display-core representation of a connected sink attached to a `dc_link`. It constructs sinks from `dc_sink_init_data`, gives each sink a monotonically increasing per-DC sink id, and exposes retain/release helpers around Linux `kref`.

## Important APIs and Data Structures

- `dc_sink_create(const struct dc_sink_init_data *init_params)` allocates, constructs, initializes the refcount, and returns a sink or `NULL`.
- `dc_sink_retain(struct dc_sink *sink)` and `dc_sink_release(struct dc_sink *sink)` manage ownership through `kref_get` and `kref_put`.
- `dc_sink_construct(...)` initializes `sink_signal`, `link`, `ctx`, converter/audio flags, dongle max pixel clock, `dc_container_id`, and `sink_id`.
- `dc_sink_free(struct kref *kref)` releases `dc_container_id` and the sink object.
- Core data structures are `struct dc_sink`, `struct dc_sink_init_data`, `struct dc_link`, and `struct dc_context`.

## Control Flow

Creation starts in `dc_sink_create`: `kzalloc_obj(*sink)` allocates a zeroed sink, `dc_sink_construct` verifies `init_params->link` and fills fields, and then `kref_init` establishes single ownership. Construction fails only for missing link data, in which case the allocated object is freed.

Lifetime is conventional reference-count flow. Callers retain before sharing and release when done. The final release enters `dc_sink_free`, where dynamically allocated container-id storage is freed before the sink itself. There is no separate destructor path beyond `kref`.

## Dependencies

This file depends on `dm_services.h`, `dm_helpers.h`, and `core_types.h`. Allocation and deallocation use DC/Linux wrappers such as `kzalloc_obj`, `kfree`, `kref_init`, `kref_get`, `kref_put`, and `container_of`. It relies on `init_params->link->ctx->dc_sink_id_count` as shared ID state.

## Integration Points

Streams retain sinks in `dc_stream_construct` and release them in stream destruction, so sink lifetime must outlive all stream states that reference it. The link pointer is preserved directly and provides the context and connector identity used by later stream/resource code. EDID-derived fields populated elsewhere in `struct dc_sink` are not initialized here but are consumed by `dc_stream.c`.

## Risks

- `dc_sink_construct` increments `dc_sink_id_count` without locking; callers must provide serialization through higher display-core paths.
- `dc_sink_retain` and `dc_sink_release` do not check for `NULL`, unlike some stream/state release helpers.
- The sink stores a raw `dc_link *`; link lifetime must be guaranteed externally.
- If `dc_container_id` ownership conventions change, the unconditional `kfree` in `dc_sink_free` is a likely mismatch point.

## Test and Build Signals

Build coverage must include AMD DC core object compilation and headers defining `struct dc_sink`. Runtime signals are connector hotplug/sink creation paths, stream creation from a sink, and reference-count correctness under repeated connect/disconnect. Useful failure signatures include null-pointer faults in sink retain/release, duplicate sink IDs, leaks in `dc_container_id`, or use-after-free involving stream-held sink references.
