# Research: sources/llvm-project/libcxx/test/std/utilities/format/format.range/format.range.fmtmap/format.functions.tests.h

## Purpose
This shared test header defines the core map range formatting corpus used by multiple format-function tests. It covers map formatting for character, boolean, integral, floating-point, pointer, string, custom-handle, and adaptor map-like inputs.

## Important APIs/Data Structures
The header uses standard map-like containers including `std::map`, `std::multimap`, `std::unordered_map`, `std::unordered_multimap`, and C++23 flat-map variants when available. It defines an `adaptor` class with `key_type`, `mapped_type`, `begin`, and `end`, then asserts `std::format_kind<adaptor> == std::range_format::map`. Shared callbacks `check` and `check_exception` let callers plug in `format`, `vformat`, or other APIs.

## Control Flow
Each `test_*` function constructs an input map-like range and calls `check` for valid output and `check_exception` for invalid format specs. Cases cover default map syntax, outer width/alignment/fill, dynamic width, `n` no-braces form, `m` map form, nested element specs after the second colon, invalid signs, alternate forms, zero padding, precision, locale form, invalid nested types, and too-few-argument dynamic widths. `format_tests` invokes all category tests for the requested character type.

## Dependencies
The header includes map containers, `<format>`, algorithms, `format.functions.common.h`, `make_string.h`, `platform_support.h`, and `test_macros.h`. It depends on helper macros such as `SV`, `STR`, invalid-type generators, and custom `status` formatting from the common helper.

## Integration Points
This header is the common behavioral specification for map range formatting across `std::format` and `std::vformat` tests. It isolates case data from API-specific invocation and exception-checking mechanics.

## Risks
Because this is a header-only test corpus, failures appear in whichever driver includes it. Some cases depend on deterministic ordering from ordered maps or intentionally limited expectations for unordered maps with small controlled inputs. Exception strings are tightly coupled to libc++ diagnostics.

## Test/Build Signals
The header itself is not a standalone test. Its signals are produced by including pass files, which run `format_tests<CharT>` and report output or expected-exception failures.
