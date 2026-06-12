# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.member/path.gen/lexically_relative_and_proximate.pass.cpp

## Purpose
Tests `path::lexically_relative` and `path::lexically_proximate`.

## Important APIs/Data Structures
`lexically_relative(path const&)`, `lexically_proximate(path const&)`, path equality helpers, assertion macros, and allocation counters.

## Control Flow
The test compares input/base pairs against expected relative or proximate results, including cases where relative computation is impossible and proximate falls back to the original path.

## Dependencies
Depends on `path_helper.h`, concat macros, assertion macros, allocation counters, and filesystem headers.

## Integration Points
Builds on decomposition and lexical normalization semantics for path-only relative computations.

## Risks
Root-name mismatches, absolute/relative mismatches, and dot-dot accounting can produce incorrect relative paths.

## Test/Build Signals
Runtime cases validate expected relative/proximate outputs in a filesystem-independent way.
