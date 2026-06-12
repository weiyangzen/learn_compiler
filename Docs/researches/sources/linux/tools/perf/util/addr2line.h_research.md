# Research: sources/linux/tools/perf/util/addr2line.h

## Purpose

Declares the addr2line resolution entry point for perf.

## Important APIs/Data Structures

Forward-declares `struct dso`, `struct inline_node`, and `struct symbol`; declares `cmd__addr2line` with DSO name, address, output file/line pointers, DSO cache, inline unwind flag, inline node, and symbol.

## Control Flow

Callers invoke `cmd__addr2line` to resolve one address and optionally collect inline frames; implementation handles subprocess lifecycle.

## Dependencies

Includes Linux integer types and requires bool availability from including context.

## Integration Points

Included by source-line and symbol resolution code that bridges perf samples to debug file/line information.

## Risks

Ownership of returned `file` string is with caller; inline node mutation depends on valid `dso` and `sym`.

## Test/Build Signals

Compile users and validate resolved file/line plus inline output from `perf report`/annotation paths.
