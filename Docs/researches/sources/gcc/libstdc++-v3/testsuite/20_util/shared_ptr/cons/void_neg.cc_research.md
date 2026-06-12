# Research: sources/gcc/libstdc++-v3/testsuite/20_util/shared_ptr/cons/void_neg.cc

## Purpose
Verifies a specific `std::shared_ptr` constructor or constructor-adjacent conversion case, focusing on ownership semantics, overload participation, or regressions named by defect/PR IDs. This is intentionally a rejection test, so preserving overload exclusion or deleted-operation diagnostics is the goal.

## Important APIs and Data Structures
Key APIs used: `std::shared_ptr<void>`, `static_assert`.

## Control Flow
Execution is split into helper test functions `test01`, each isolating one scenario before `main` runs them in order. This is a negative compile test: the interesting path is that a forbidden call is formed and DejaGNU checks for the expected diagnostic rather than successful execution.

## Dependencies
Standard headers: `<memory>`.

## Integration Points
Integrates with libstdc++ `shared_ptr`/`weak_ptr` implementation details indirectly through the public API and regression-focused coverage for control-block behavior.

## Risks
Diagnostic matching can be brittle if wording changes, although these files usually keep the checks broad enough to survive routine compiler message churn. Compile-time coverage is narrow by design; it proves specific instantiations or language-mode properties, not broad runtime behavior. Expected-failure annotations and targeted diagnostics encode compiler/library assumptions that may need adjustment when the implementation evolves.

## Test and Build Signals
DejaGNU directives: `// { dg-do compile { target c++11 } }`; `// { dg-require-effective-target hosted }`; `std::shared_ptr<void> p((void*)nullptr);   // { dg-error "here" }`; `// { dg-error "incomplete" "" { target *-*-* } 0 }`; `// { dg-prune-output "invalid application of 'sizeof' to a void type" }`. This is an expected-failure compile test; the build is considered correct only if the specified bad construct is rejected.
