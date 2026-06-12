# Research: sources/llvm-project/libc/test/src/math/sdcomp26094.h

## Purpose
`sdcomp26094.h` stores a named regression input set for SDCOMP-26094. The values are constexpr 32-bit float encodings intended for tests that need to replay this specific issue.

## Important APIs/Data Structures
- `LIBC_NAMESPACE::testing::SDCOMP26094_VALUES` is a `cpp::array<uint32_t, 10>` containing exact hexadecimal bit patterns.
- The namespace is `LIBC_NAMESPACE_DECL::testing`, matching LLVM libc test helper conventions.

## Control Flow
- The header has no runtime control flow; consumers iterate the constexpr array and reinterpret entries as float inputs as needed.

## Dependencies
- Direct includes: `hdr/stdint_proxy.h`, `src/__support/CPP/array.h`, `src/__support/macros/config.h`.
- Depends on LLVM libc `cpp::array`, `uint32_t`, and namespace configuration macros.

## Integration Points
- Acts as a shared regression dataset for math tests that reference SDCOMP-26094.
- Because this file only exposes data, integration is through include-time access to `SDCOMP26094_VALUES`.

## Risks
- The values are opaque without the external issue context, so accidental edits can silently weaken regression coverage.
- Consumers must preserve exact bit-pattern interpretation; decimal conversion would lose the intent of the dataset.

## Test/Build Signals
- Build signal: consumers compile with the array available in `LIBC_NAMESPACE::testing`.
- Runtime signal: downstream regression tests exercise all ten values without failures.
- No test was run for this research item; observations are from static inspection of the listed source file only.
