# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path_helper.h

## Purpose
Provides shared helpers and representative path test data for libc++ filesystem path tests.

## Important APIs/Data Structures
`PathReserve`, `PathEq`, `PathEqIgnoreSep`, `IterEnd`, `StrEnd`, `StrLen`, `PathList`, `PathListSize`, `MultiStringType`, and `MKSTR`.

## Control Flow
Helper functions compare paths, normalize preferred separators, locate null terminators in iterator ranges, and expose a fixed table of edge-case path spellings used by multiple tests.

## Dependencies
Depends on `<filesystem>`, `<iterator>`, `<cstddef>`, and `make_string.h`.

## Integration Points
Centralizes path cases and comparison utilities for append, assign, construct, lexical, and observer tests.

## Risks
Because many tests consume `PathList`, changing it can broadly alter coverage. `PathReserve` intentionally reaches into native string capacity and is sensitive to implementation details.

## Test/Build Signals
Build success of dependent tests and consistent helper results are the validation signals.
