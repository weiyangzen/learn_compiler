# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/path/assign/copy.cc

## Purpose
This file validates `std::filesystem::path` path assignment behavior. It checks that the library accepts the intended inputs and produces the expected normalized, compared, queried, or converted path form.

## Important APIs/Data Structures
Key surfaced names in this file include `path`, `compare_paths`, `move`, `c_str`, `begin`, `clear`.
The include set shows the test boundary: `<filesystem>`, `<testsuite_fs.h>`, `<testsuite_hooks.h>`.

## Control Flow
`main()` drives the test by calling test01, test02, test03, test04. Those helpers build representative inputs, evaluate 2 `VERIFY` checks, and rely on the testsuite harness to flag any failed predicate or unexpected exception.

## Dependencies
Direct includes: `<filesystem>`, `<testsuite_fs.h>`, `<testsuite_hooks.h>` `testsuite_hooks.h` supplies the `VERIFY` assertion macro used by libstdc++ runtime tests. `testsuite_fs.h` provides filesystem-specific helpers such as temporary or nonexistent paths and cleanup wrappers.

## Integration Points
DejaGNU directives set the execution mode: `dg-do run { target c++17 `, `dg-options "-Wno-self-move" `.

## Risks
Path semantics are platform-sensitive: native separators, root-name parsing, locale/encoding conversion, and `char8_t` support can all change observable results.

## Test/Build Signals
Test mode: runtime; language mode: C++17. Runtime assertion count: 2 `VERIFY` checks. Notable anchors: PR libstdc++/90557.
