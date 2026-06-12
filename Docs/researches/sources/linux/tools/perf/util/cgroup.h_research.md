# Research: sources/linux/tools/perf/util/cgroup.h

## Purpose
Declares the perf cgroup object and public cgroup management APIs.

## Important APIs/data structures
Defines `struct cgroup` with rbnode, id, name, fd, and refcount. Declares global `nr_cgroups` and `cgrp_event_expanded`, allocation/refcount helpers, evlist expansion/defaulting functions, parser hook, env lookup helpers, purge, system scan, and v2 detection.

## Control flow
The header exposes ownership through `cgroup__get` and `cgroup__put`. `read_cgroup_id` is either implemented by `cgroup.c` or compiled as an inline `-1` stub when file handles are unavailable.

## Dependencies
Includes Linux compiler, refcount, rbtree, and perf environment definitions; forward declares option, evlist, and rblist types.

## Integration points
Used by event selection, cgroup option parsing, perf env metadata, and sample processing code that needs id-to-name mapping.

## Risks
Callers must manage reference counts consistently when assigning `evsel->cgrp`. The optional `read_cgroup_id` behavior means id collection can silently be unavailable on some builds.

## Test/build signals
Header build coverage should include both `HAVE_FILE_HANDLE` paths and users that only need forward declarations.
