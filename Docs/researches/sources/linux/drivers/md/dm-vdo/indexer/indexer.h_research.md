# Research: sources/linux/drivers/md/dm-vdo/indexer/indexer.h

## Purpose

This is the public UDS indexer API header. It defines the external request model, configuration parameters, statistics, request locations, zone messages, session lifecycle functions, request launch function, and a small condition-variable wrapper used internally.

## Important APIs/Data Structures

Public types include `uds_request_type`, `uds_open_index_type`, `uds_memory_config_size_t`, `uds_record_name`, `uds_record_data`, `uds_volume_record`, `uds_parameters`, `uds_index_stats`, `uds_index_region`, `uds_zone_message_type`, `uds_zone_message`, and `uds_request`. Public functions include size computation, session create/open/suspend/resume/flush/close/destroy, stats retrieval, and request launch. `struct_group(internal, ...)` separates caller-owned request fields from indexer-maintained fields.

## Control Flow

Clients create a session, open or create an index with `uds_parameters`, fill a `uds_request` with name/data/callback/session/type, launch it asynchronously, and receive completion through the callback. Session operations can suspend, resume, flush, close, or destroy the index. Internally, zone messages reuse `uds_request` queue infrastructure for sparse-cache barriers and chapter-close announcements.

## Dependencies

It depends on Linux mutex/scheduler/types/wait headers and `funnel-queue.h`. The actual function implementations are in `index-session.c`, `index-layout.c`, and `index.c`.

## Integration Points

All listed indexer components use these shared constants and structures. `index-session.c` implements most public functions; `index.c` interprets request types, locations, and zone messages; `volume-index.c` and `open-chapter.c` use record/name/data structures.

## Risks

The `uds_request` internal fields must be treated as private; callers modifying them can break queueing and routing. The public request API is asynchronous, so callback lifetime rules are critical. Sparse and reduced memory configuration constants encode ABI-like values that must remain compatible with configuration parsing.

## Test/Build Signals

API-level tests should exercise every request type, callback status conversion, session lifecycle, stats, and invalid argument handling. Build signals include packed enum layout, `struct_group` availability, and all implementation prototypes matching declarations.
