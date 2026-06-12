# Research: sources/gcc/libstdc++-v3/testsuite/std/time/format/data_not_present_neg.cc

## Purpose
- This file is a targeted libstdc++ testsuite case that preserves a narrow standard-library behavior using either runtime `VERIFY` checks or compile-time assertions.

## Important APIs/Data Structures
- The dominant APIs are chrono-aware `std::format`, `std::vformat`, or formatter specializations that interpret chrono conversion specifiers.
- Local support types include `HMS`.

## Control Flow
- The file uses straight-line test flow: construct representative chrono/SIMD objects, invoke the public API, and assert the resulting value, formatting, or type property immediately.

## Dependencies
- Direct includes are `<chrono>`, `<format>`.

## Integration Points
- These tests bind together chrono calendar types, clocks, formatting/parsing, and optional tzdb support, so they exercise cross-header integration rather than isolated value types.
- Timezone-aware cases integrate with the tzdb loader and zone database, so they validate both chrono APIs and the external data plumbing behind those APIs.
- Compile-only placement means the integration point is mostly template instantiation, constexpr viability, and constraint checking at compile time.

## Risks
- Chrono formatting and parsing are exposed to locale data, time-zone database contents, leap-second tables, and implementation-specific epoch choices, so some expectations are intentionally libstdc++-specific.
- Negative format tests are fragile against diagnostic plumbing changes because they rely on invalid chrono-spec combinations continuing to fail during constant-evaluation format checking.
- Compile-only coverage preserves type traits and constraints well, but it cannot detect runtime output, parsing, or epoch-conversion regressions.

## Test/Build Signals
- DejaGnu directives include `// { dg-do compile { target c++20 } }`, `auto d1 = std::format("{:%w}", 10d); // { dg-error "call to consteval function" }`, `auto d2 = std::format("{:%m}", 10d); // { dg-error "call to consteval function" }`, `auto d3 = std::format("{:%y}", 10d); // { dg-error "call to consteval function" }`, `auto d4 = std::format("{:%F}", 10d); // { dg-error "call to consteval function" }`, `auto d5 = std::format("{:%T}", 10d); // { dg-error "call to consteval function" }` ....
- No `main` is required because the expected signal is compile-only acceptance or rejection.
- This is a negative compile test: success means the annotated invalid `std::format` calls keep producing compile-time errors at the marked sites.
