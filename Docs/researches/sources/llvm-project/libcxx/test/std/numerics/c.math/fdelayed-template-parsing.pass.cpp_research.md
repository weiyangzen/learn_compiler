# Research: sources/llvm-project/libcxx/test/std/numerics/c.math/fdelayed-template-parsing.pass.cpp

## Purpose
This regression test verifies that `<cmath>` builds correctly when Clang is invoked with `-fdelayed-template-parsing`. It targets a prior failure where delayed parsing interacted badly with libc++ `<cmath>` implementation details.

## Important APIs/Data Structures
The tested APIs are `std::isfinite`, `std::isinf`, and `std::isnan` from `<cmath>`. There are no custom data structures beyond simple double literals.

## Control Flow
`main()` asserts that `1.0` is finite and is neither infinite nor NaN. After `main`, the file has `using namespace std;` deliberately placed at namespace scope to keep the regression context close to historical parsing behavior.

## Dependencies
The file includes `<cmath>` and `<cassert>`. Lit directives require `fdelayed-template-parsing` support and add `-fdelayed-template-parsing` to compile flags.

## Integration Points
This is a compiler-option integration test for libc++ `<cmath>`, not a numerical algorithm test. It ensures the header remains compatible with Clang's delayed template parsing mode.

## Risks
The test only runs where the lit feature is available. Its simple runtime assertions are secondary; the meaningful signal is successful compilation under the special flag.

## Test/Build Signals
Passing confirms `<cmath>` can be parsed and instantiated under delayed template parsing and that basic classification functions are callable.
