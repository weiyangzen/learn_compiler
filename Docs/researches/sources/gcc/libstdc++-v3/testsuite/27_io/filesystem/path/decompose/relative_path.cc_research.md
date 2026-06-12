# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/path/decompose/relative_path.cc

## Purpose
This file validates `std::filesystem::path` path decomposition queries. It checks that the library accepts the intended inputs and produces the expected normalized, compared, queried, or converted path form.

## Important APIs/Data Structures
Key surfaced names in this file include `path`, `relative_path`, `has_root_name`, `has_root_path`.
The include set shows the test boundary: `<filesystem>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`, `<iostream>`.

## Control Flow
`main()` drives the test by calling test01, test02. Those helpers build representative inputs, evaluate 5 `VERIFY` checks, and rely on the testsuite harness to flag any failed predicate or unexpected exception.

## Dependencies
Direct includes: `<filesystem>`, `<testsuite_hooks.h>`, `<testsuite_fs.h>`, `<iostream>` `testsuite_hooks.h` supplies the `VERIFY` assertion macro used by libstdc++ runtime tests. `testsuite_fs.h` provides filesystem-specific helpers such as temporary or nonexistent paths and cleanup wrappers.

## Integration Points
DejaGNU directives set the execution mode: `dg-do run { target c++17 `.

## Risks
Path semantics are platform-sensitive: native separators, root-name parsing, locale/encoding conversion, and `char8_t` support can all change observable results.

## Test/Build Signals
Test mode: runtime; language mode: C++17. Runtime assertion count: 5 `VERIFY` checks. Notable anchors: 8.4.9 path decomposition [path.decompose].
