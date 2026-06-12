# Research: sources/gcc/libstdc++-v3/testsuite/20_util/polymorphic_allocator/select.cc

## Purpose
Validates that `std::pmr::polymorphic_allocator::select_on_container_copy_construction` returns the default resource allocator unless the source allocator already uses the current default resource.
This is a runtime semantic coverage; The file drives the library through executable test functions and uses `VERIFY` assertions to confirm observable behavior.

## Important APIs/Data Structures
- Primary library surface: `std::pmr::polymorphic_allocator`.
- Public headers under test: `<memory_resource>`, `<testsuite_allocator.h>`.
- Local helper types: `X`.
- Test entry points/helpers: `test01()`, `test02()`.

## Control Flow
- `main()` dispatches to `test01()`, `test02()`.
- Runtime validation is carried by `6` `VERIFY` checks that assert observable behavior.

## Dependencies
- Standard library dependencies: `<memory_resource>`.
- GCC testsuite scaffolding: `<testsuite_allocator.h>`.
- Harness directives influence the build with `"" { *-*-*`.

## Integration Points
- The test integrates at the public-header level only, which is intentional because testsuite coverage is supposed to model user-facing inclusion patterns.

## Risks
- The test is small, but it still depends on public-header behavior remaining stable across language modes and target-specific harness options.

## Test/Build Signals
- Harness mode: `run { target c++17 `.
- Language mode signal: `c++17`.
- Passing requires the test binary to execute without triggering `VERIFY` failures.
