# Research: sources/linux/net/rds/info.h

## Purpose
`info.h` declares the small public interface used by RDS info producers and the getsockopt dispatcher in `info.c`.

## Important APIs/Data Structures
The header defines `struct rds_info_lengths`, an opaque `struct rds_info_iterator`, the `rds_info_func` callback type, and prototypes for registering, deregistering, copying, unmapping, and serving getsockopt info requests.

## Control Flow
The callback contract is the main control-flow rule: a producer receives the socket, available byte length, iterator, and lengths structure; it must fill `lens->nr` and `lens->each`, and copy records through `rds_info_copy` only when they fit. `rds_info_getsockopt` then compares `nr * each` with the supplied buffer size.

## Dependencies
`info.h` relies on kernel socket and user pointer types being visible through including translation units. It is included by `rds.h`, which makes the info callback type available throughout RDS.

## Integration Points
Transport stats, core stats, connection snapshots, and receive queue snapshots use this header to plug into the common user-visible info API. The opaque iterator prevents producers from depending on page-pinning details in `info.c`.

## Risks
The interface depends on producer discipline rather than type enforcement. A producer that reports the wrong element size, copies despite insufficient length, or forgets to unmap before blocking can break the snapshot semantics or trigger memory faults.

## Test/Build Signals
Build signals are straightforward prototype consistency. Runtime validation comes from getsockopt callers that probe length, retry with a right-sized buffer, and confirm each option reports a stable element size and record count.
