# Research: sources/llvm-project/libcxx/test/selftest/link.pass.mm/compile-error.link.pass.mm

## Purpose
Probes libc++ lit suffix semantics for Objective-C++ files by forcing compile success/failure, link success/failure, or runtime success/failure and checking the expected lit status.

## Important APIs/Data Structures
- Uses tiny `main` functions, invalid `Foo::x` type lookup for compile errors, undefined external calls for link errors, nonzero returns for run errors, and Objective-C `@interface` declarations in `.mm` files where applicable.
- Local helper names detected: Foo.

## Control Flow
- The filename suffix controls whether lit stops after linking or requires execution. XFAIL markers document cases where the deliberately bad phase must not be reported as a passing test.

## Dependencies
- Depends on libc++ lit substitutions, the configured compiler/linker/executor, and any tools/features named by directives.

## Integration Points
- Guards the mapping from libc++ filename suffixes such as `.pass`, `.link.pass`, `.link.fail`, and `.mm` to test phases.

## Risks
- Accidentally running link-only tests, skipping runtime for pass tests, Objective-C++ unavailability, or warning-policy changes can produce misleading selftest results.

## Test/Build Signals
- Observed lit directives: REQUIRES: objective-c++ | XFAIL: *.
- Passing or expected-failing lit status is the primary build signal for this selftest.
