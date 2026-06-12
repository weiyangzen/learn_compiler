# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.member/path.gen/lexically_normal.pass.cpp

## Purpose
Validates `std::filesystem::path::lexically_normal`.

## Important APIs/Data Structures
`lexically_normal()`, `PathEq`, `PathEqIgnoreSep`, path helper cases, and allocation counters.

## Control Flow
The test runs a table of input paths through lexical normalization and compares the normalized path to expected output without touching the filesystem.

## Dependencies
Depends on `path_helper.h`, `count_new.h`, assertion macros, concat macros, and filesystem headers.

## Integration Points
Covers purely lexical cleanup used by higher-level relative/proximate operations and user code.

## Risks
Dot-dot cancellation, root preservation, duplicate separators, and trailing slash handling can regress subtly.

## Test/Build Signals
Passing assertions confirm normalized strings and no filesystem access is required.
