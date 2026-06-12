# Research: sources/linux/tools/perf/util/addr_location.c

## Purpose

Provides lifecycle helpers for `struct addr_location`, the object carrying resolved sample address context.

## Important APIs/Data Structures

Implements `addr_location__init`, `addr_location__exit`, and `addr_location__copy`. The structure contains thread, map, symbol, srcline, address, CPU mode, filters, CPU/socket/parallelism, and latency fields.

## Control Flow

Init clears pointers and sets defaults including `parallelism = 1`. Exit drops map and thread references. Copy releases destination references, copies the whole struct, then increments references for source thread and map.

## Dependencies

Depends on perf map, maps, and thread reference helpers.

## Integration Points

Used by sample preprocessing and hist building to transfer resolved address/thread/map context safely.

## Risks

`addr_location__copy` overwrites destination fields after dropping references; callers must not pass uninitialized destinations unless their pointer fields are safe. `sym` and `srcline` are borrowed and not refcounted here.

## Test/Build Signals

Reference-count tests around sample preprocess/exit/copy, leak checking, and hist creation from samples.
