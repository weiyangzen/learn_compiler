# Research: sources/gcc/libstdc++-v3/include/bits/concept_check.h

## Purpose
`bits/concept_check.h` is a thin configuration header that turns libstdc++'s legacy concept-check macros on or off. It gives internal code a uniform way to express "concept requirements" without forcing those checks into every build.

## Important APIs/Data Structures
- Macros only; there are no runtime data structures.
- When `_GLIBCXX_CONCEPT_CHECKS` is not defined, the header defines no-op forms of:
  - `__glibcxx_function_requires(...)`
  - `__glibcxx_class_requires`
  - `__glibcxx_class_requires2`
  - `__glibcxx_class_requires3`
  - `__glibcxx_class_requires4`
- When checks are enabled, it includes `bits/boost_concept_check.h` and maps the same macros to `__gnu_cxx::__function_requires` and `_GLIBCXX_CLASS_REQUIRES*` helpers.

## Control Flow
- The entire file is compile-time control flow.
- First it checks `_GLIBCXX_CONCEPT_CHECKS`. If absent, all requirement macros erase to nothing, so annotated call sites compile with zero checking overhead.
- If present, macro expansions inject template-instantiation based concept checks at use sites. Variadic macro usage avoids preprocessor breakage for concept templates that take multiple parameters.

## Dependencies
- Always includes `bits/c++config.h`.
- Only when checks are enabled does it depend on `bits/boost_concept_check.h` and the legacy SGI/Boost-style concept checking machinery in `__gnu_cxx`.
- It also relies on GCC variadic macro support, explicitly silencing `-Wvariadic-macros`.

## Integration Points
- Internal libstdc++ headers and sources annotate "concept requirements" sites with these macros; this file centralizes whether those annotations become active checks.
- Because it is an internal compatibility layer, it bridges older pre-C++20 concept-check infrastructure rather than modern language concepts.

## Risks
- Checks are disabled by default, so many annotated requirements are advisory unless the library/toolchain is configured to enable them.
- Macro-based concept checking is fragile compared with modern constraints: errors surface via template instantiation noise and depend on preprocessor correctness.
- The header comments explicitly note that freestanding implementations do not support this path, so downstream assumptions about availability can fail outside hosted builds.

## Test/Build Signals
- `_GLIBCXX_CONCEPT_CHECKS` is the main build-time switch; coverage should include at least one configuration with it enabled because the enabled path includes extra headers and macro expansions.
- The lack of runtime code means useful validation is compile-only: confirm annotated sites still compile in the default disabled mode and produce meaningful failures in the enabled mode.
- The header's role is narrow but high fan-out; small macro regressions could break many unrelated containers/algorithms during template instantiation.
