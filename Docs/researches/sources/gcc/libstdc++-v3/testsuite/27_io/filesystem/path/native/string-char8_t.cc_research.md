# Research: sources/gcc/libstdc++-v3/testsuite/27_io/filesystem/path/native/string-char8_t.cc

## Purpose
This file validates `std::filesystem::path` native-string conversion in the focused case named `string char8_t`. It checks that the library accepts the intended inputs and produces the expected normalized, compared, queried, or converted path form.

## Important APIs/Data Structures
Key surfaced names in this file include `string_type`, `native`, `c_str`, `string`, `wstring`, `u8string`, `u16string`, `u32string`.
The include set shows the test boundary: `<filesystem>`, `<string>`, `<testsuite_hooks.h>`.

## Control Flow
`main()` drives the test by calling test01, test02. Those helpers build representative inputs, evaluate 14 `VERIFY` checks, and rely on the testsuite harness to flag any failed predicate or unexpected exception.

## Dependencies
Direct includes: `<filesystem>`, `<string>`, `<testsuite_hooks.h>` `testsuite_hooks.h` supplies the `VERIFY` assertion macro used by libstdc++ runtime tests. Wide-character support is conditionally relevant through `_GLIBCXX_USE_WCHAR_T` or explicit `wchar_t` coverage.

## Integration Points
DejaGNU directives set the execution mode: `dg-options "-fchar8_t" `, `dg-do run { target c++17 `, `dg-require-filesystem-ts "" `. The test is integrated into the filesystem TS gating used by libstdc++ to skip unsupported targets. Implementation feature macros influence the active branches: `_GLIBCXX_USE_WCHAR_T`, `_GLIBCXX_USE_CHAR8_T`.

## Risks
Path semantics are platform-sensitive: native separators, root-name parsing, locale/encoding conversion, and `char8_t` support can all change observable results. Encoding and locale assumptions can make the result target-dependent even when the API surface is standard.

## Test/Build Signals
Test mode: runtime; language mode: C++17. Runtime assertion count: 14 `VERIFY` checks.
