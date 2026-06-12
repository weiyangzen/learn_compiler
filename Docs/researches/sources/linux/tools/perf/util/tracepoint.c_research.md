# Research: sources/linux/tools/perf/util/tracepoint.c

## Purpose
Validates tracepoint names against tracingfs/debugfs by checking event directories and id files.

## Important APIs/Data Structures
- Primary symbols visible in this file: tp_event_has_id(), is_valid_tracepoint().
- The file's public surface should be interpreted together with the companion header or implementation in this same work item when one exists.

## Control Flow
A system:event string is split, the system directory is resolved, event directories are scanned, and a valid id file confirms the tracepoint.

## Dependencies
- Direct includes observed in the file: "tracepoint.h", <errno.h>, <fcntl.h>, <stdio.h>, <stdlib.h>, <sys/param.h>, <unistd.h>, <api/fs/tracing_path.h>, "fncache.h".
- The report intentionally treats those include names as dependency signals only; it does not rely on unlisted source files for behavioral claims.

## Integration Points
Used by parsers and trace-event recording paths before accepting tracepoint selectors.

## Risks
Input parsing mutates a duplicate string but depends on a colon separator; filesystem races and permissions can produce false negatives.

## Test/Build Signals
- Validate existing, missing, malformed, and permission-denied tracepoint strings against mounted and unmounted tracingfs.
