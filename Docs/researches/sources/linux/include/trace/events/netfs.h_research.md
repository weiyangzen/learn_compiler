# Research: sources/linux/include/trace/events/netfs.h

## Purpose
Defines the `netfs` trace system for network filesystem read, write, cache-copy, subrequest, folio, collection, and reference-count diagnostics.

## Important APIs/Data Structures
Exports enum/string tables for read/write origins, request traces, subrequest sources, failures, refcount changes, folio changes, contiguous collection, donation, and folio-queue events. Trace events include `netfs_read`, `netfs_rreq`, `netfs_sreq`, `netfs_failure`, `netfs_rreq_ref`, `netfs_sreq_ref`, `netfs_folio`, `netfs_write_iter`, `netfs_write`, `netfs_copy2cache`, `netfs_collect*`, and `netfs_folioq`.

## Control Flow
Call sites snapshot `struct netfs_io_request`, `struct netfs_io_subrequest`, `struct folio`, `struct folio_queue`, stream, cache-cookie, and inode state. The trace flow follows request creation, splitting, submission, retry/failure, folio state transitions, write collection, and final cleanup/reference changes.

## Dependencies
Includes `linux/tracepoint.h`; depends on netfs core types, fscache cookie fields, folio helpers, iov iter state, and atomic counters supplied by including compilation units. The enum declaration guard avoids double enum definitions across multi-read trace inclusion.

## Integration Points
Netfs library and users such as cache-backed network filesystems emit these events to diagnose readahead, direct I/O, writeback, writethrough, copy-to-cache, and folio queue behavior. Trace output uses compact debug IDs for correlating request and subrequest lifecycles.

## Risks
The trace ABI is broad and tied to many enum values; renaming or reordering states affects tooling. Some events dereference request inode/cache fields and folio mappings, so caller lifetime discipline is important. High-volume I/O can produce dense traces.

## Test/Build Signals
Build signals are successful enum export and trace generation. Runtime signals are coherent `R=<debug_id>` request streams, matching subrequest indexes, symbolic source/trace labels, and failure events carrying expected error values during injected I/O failures.
