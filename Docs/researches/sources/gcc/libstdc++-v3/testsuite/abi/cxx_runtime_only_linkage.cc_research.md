# Research: sources/gcc/libstdc++-v3/testsuite/abi/cxx_runtime_only_linkage.cc

## Purpose
- Link-only smoke test that a trivial C program can link against the C++ runtime support library `libsupc++` without requiring the full libstdc++ library.

## Important APIs/Data Structures
- Only defines `int main() { return 0; }`.
- The real payload is the driver option `-x c -lsupc++` from dg directives.

## Control Flow
- Builds and links a C-language translation unit.
- Success means the runtime-only library is linkable in this configuration.

## Dependencies
- Depends on the linker finding `libsupc++`.
- dg directives force C compilation mode and link execution stage.

## Integration Points
- Exercises a packaging and linkage boundary between libsupc++ and the rest of libstdc++.
- Relevant to environments that use low-level C++ runtime facilities without the full standard library.

## Risks
- The test is intentionally shallow; it does not call any runtime symbols, so some missing-symbol issues could go unnoticed until real use.
- Toolchain-specific linker behavior can affect results.

## Test/Build Signals
- `dg-do link` and `dg-options "-x c -lsupc++"` are the key build signals: linkability, not runtime semantics, is being verified.
