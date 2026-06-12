# Research: sources/gcc/libstdc++-v3/testsuite/util/testsuite_string.h

## Purpose
Provides a single testsuite string alias that selects either debug-mode strings or normal standard strings depending on build macros, allowing tests to write against `__gnu_test::string` / `wstring` uniformly.

## Important APIs/data structures
- `__gnu_test::string`
- `__gnu_test::wstring`

## Control flow
- If both `_GLIBCXX_DEBUG` and `_GLIBCXX_TEST_DEBUG_STRING` are defined, the aliases bind to `__gnu_debug::string` and `__gnu_debug::wstring`.
- Otherwise they bind to `std::string` and `std::wstring`.

## Dependencies
- Either `<debug/string>` or `<string>` depending on configuration.

## Integration points
- Lets individual tests opt into debug-string coverage without rewriting all string type names.
- Works as a lightweight abstraction layer over libstdc++ debug mode.

## Risks
- Behavior changes silently based on macros, so tests may exercise different implementations across build modes.
- Minimal abstraction; any APIs specific to debug strings must still be handled by the calling tests.

## Test/build signals
- Pure configuration alias header.
- Macro-controlled include choice clearly signals debug-mode coverage is an expected test dimension.
