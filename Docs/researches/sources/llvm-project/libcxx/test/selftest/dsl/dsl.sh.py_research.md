# Research: sources/llvm-project/libcxx/test/selftest/dsl/dsl.sh.py

## Purpose
Exercises the Python `libcxx.test.dsl` helper layer by constructing a fake lit `TestingConfig` from the active test run and running unittest cases against compile probes, source builds, program execution, locale checks, macro extraction, features, and parameters.

## Important APIs/Data Structures
- Tests `hasCompileFlag`, `sourceBuilds`, `programOutput`, `programSucceeds`, `hasAnyLocale`, `compilerMacros`, `featureTestMacros`, `Feature`, `Parameter`, and action helpers such as `AddCompileFlag` and `AddFeature`.
- Local support includes `SetupConfigs`, `getSubstitution`, `findIndex`, and newline normalization for platform-specific program output.
- Local helper names detected: SetupConfigs, TestHasCompileFlag, TestSourceBuilds, TestProgramOutput, TestProgramSucceeds, TestHasLocale, TestCompilerMacros, TestFeatureTestMacros, TestFeature, TestParameter.

## Control Flow
- Lit invokes the script with source root, temp exec root, and a base64-pickled substitution table. The script imports in-tree lit/libcxx utilities, rebuilds a minimal config in `setUp`, and `unittest` methods mutate substitutions or parameters before asserting results and exceptions.
- Some tests compile and run generated C++ snippets, so the control path crosses Python, lit substitutions, the compiler, linker, and executor.

## Dependencies
- Python standard library modules, in-tree `libcxx.test.dsl`, in-tree `lit`, active compiler/linker substitutions, `%{temp}`, and the serialized `%{substitutions}` from `lit.local.cfg`.
- Source includes: <cstdio>, <cstdio>, <cassert>, <string>, <cstdio>, <cstdio>.

## Integration Points
- Provides direct regression coverage for the DSL that libc++ configuration files use to add features, flags, and parameters across the wider test suite.

## Risks
- Failures can be caused by host toolchain, locale availability, remote execution, stdout/stderr merging, or stale fake-config assumptions rather than by a single Python helper.

## Test/Build Signals
- Passing or expected-failing lit status is the primary build signal for this selftest.
