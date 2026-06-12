# Research: sources/llvm-project/libcxx/test/std/input.output/filesystems/class.path/path.member/path.native.obs/named_overloads.pass.cpp

## Purpose
Tests named native-format string observers for `std::filesystem::path`.

## Important APIs/Data Structures
`string`, `wstring`, `u8string`, `u16string`, `u32string`, allocator-aware overloads, and conversion helpers.

## Control Flow
The test constructs paths and verifies named native observers return expected string values for each character type.

## Dependencies
Depends on localization, filesystem, strings, assertion macros, allocation counters, and string helper headers.

## Integration Points
Native observers expose platform spelling for APIs and diagnostics while sharing conversion code with generic observers.

## Risks
Native encoding, allocator behavior, and char8_t compatibility are platform- and standard-version-sensitive.

## Test/Build Signals
Runtime assertions validate return values and allocation behavior.
