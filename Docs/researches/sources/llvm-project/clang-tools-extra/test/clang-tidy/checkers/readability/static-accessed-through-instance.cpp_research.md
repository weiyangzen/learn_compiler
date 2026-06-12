# Research: sources/llvm-project/clang-tools-extra/test/clang-tidy/checkers/readability/static-accessed-through-instance.cpp

## Purpose
This is a clang-tidy lit test for readability-static-accessed-through-instance rewriting of static member access through instances into qualified access. It uses focused source snippets to assert diagnostics and fix-it output for the checker behavior named by the file.

## Important APIs/Data Structures
The main APIs under test are the clang-tidy check `readability-static-accessed-through-instance`, the `%check_clang_tidy` harness or direct `clang-tidy` invocation, and FileCheck directives such as `CHECK-MESSAGES` and `CHECK-FIXES`. Local data structures include OutEnum, C, E, CC, V, T.

Concrete entities observed in this file:
- Includes: <__clang_cuda_builtin_vars.h>.
- Macros: FOO, X.
- Types/enums: OutEnum, C, E, CC, V, T, U, SP, Q, Qptr.
- Functions/declarations: foo, mf, g, i, j, h, a, k, f, static_through_instance, usep, usensp.
- Top-level/local notable variables: x, nsx, v, t, u, I, K, y.

## Control Flow
Lit runs the command(s) declared by `RUN:` and pipes the source through clang-tidy. The test body then drives matcher paths with declarations/functions such as foo, mf, g, i, j, h, a, k; `CHECK-MESSAGES` validates diagnostic locations and `CHECK-FIXES` validates rewritten source where fix-its are expected.

Key execution directives:
- `%check_clang_tidy %s readability-static-accessed-through-instance %t -- --fix-notes -- -isystem %S/Inputs/static-accessed-through-instance`

## Dependencies
Depends on LLVM lit substitutions, clang-tidy, FileCheck/count utilities, and the language flags in the `RUN:` lines. Source-level dependencies are <__clang_cuda_builtin_vars.h>; macros involved include FOO, X.

## Integration Points
Integrated under `clang-tools-extra/test/clang-tidy/checkers/readability` as regression coverage for `readability-static-accessed-through-instance`. It exercises the checker through the public test harness rather than calling implementation classes directly, so failures usually point to diagnostic text, matcher coverage, fix-it generation, or option parsing regressions.

## Risks
Important risks are false positives/negatives around the covered language constructs, unstable fix-it formatting, and source locations drifting when snippets change. Macro-heavy or standard-version-specific cases are especially sensitive because clang-tidy must avoid rewriting tokens that come from unsafe expansions or unsupported language forms.

## Test/Build Signals
Test/build signals: 406 line(s), 1 `RUN:` command(s), 76 FileCheck-style directive(s), 33 fix-it expectation marker(s), and 37 expected warning text occurrence(s). Required lit features: none. Unsupported environments: none.

Representative source/config anchors:
- `#include <__clang_cuda_builtin_vars.h>`
- `enum OutEnum {`
- `E0,`
