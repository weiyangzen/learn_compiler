# Research: sources/linux/tools/perf/util/copyfile.h

## Purpose
Declares perf file-copy helper APIs.

## Important APIs/data structures
Declares `copyfile`, `copyfile_mode`, `copyfile_ns`, and `copyfile_offset`; forward declares `struct nsinfo`.

## Control flow
The header contains no runtime logic. Function names encode behavior: default mode, explicit mode, namespace-aware copy, and fd/offset range copy.

## Dependencies
Includes Linux types, sys/types for `mode_t` and `loff_t`, and fcntl.

## Integration points
Used by symbol/cache and namespace-aware code that needs to materialize files locally.

## Risks
Callers must understand that `copyfile_offset` operates on already-open descriptors and that higher-level copy helpers may not overwrite existing destinations.

## Test/build signals
Build validates function signatures against implementation and namespace users.
