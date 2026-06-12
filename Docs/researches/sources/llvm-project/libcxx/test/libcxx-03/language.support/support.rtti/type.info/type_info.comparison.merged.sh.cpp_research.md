# Research: sources/llvm-project/libcxx/test/libcxx-03/language.support/support.rtti/type.info/type_info.comparison.merged.sh.cpp

## Purpose
This file shell-lit test for merged `type_info` comparison semantics across multiple translation units. It belongs to the language-support ABI/runtime behavior portion of the requested subset.

Source intent cues:
- In MSVC mode, the two anonymous types have identical type index in both object files.

## Important APIs/Data Structures
- standard API references: `std::vector`, `std::type_index`.
- local functions/helpers: `register1`, `register2`, `main`, `assert`.

Observed includes:
- `cassert`
- `typeindex`
- `vector`

## Control Flow
Lit executes the explicit RUN pipeline, often compiling the same source under different macros or exception settings, then links/runs the produced executable to check cross-translation-unit behavior.

## Dependencies
Included headers/local helpers: `cassert`, `typeindex`, `vector`.
Lit directives and feature gates: `// UNSUPPORTED: no-rtti` `// XFAIL: msvc` `// RUN: %{cxx} %s %{flags} %{compile_flags} -c -o %t.tu1.o -DTU1 -D_LIBCPP_TYPEINFO_COMPARISON_IMPLEMENTATION=1` `// RUN: %{cxx} %s %{flags} %{compile_flags} -c -o %t.tu2.o -DTU2 -D_LIBCPP_TYPEINFO_COMPARISON_IMPLEMENTATION=1` `// RUN: %{cxx} %s %{flags} %{compile_flags} -c -o %t.main.o -DMAIN -D_LIBCPP_TYPEINFO_COMPARISON_IMPLEMENTATION=1` `// RUN: %{cxx} %t.tu1.o %t.tu2.o %t.main.o %{flags} %{link_flags} -o %t.exe` `// RUN: %{exec} %t.exe`.

## Integration Points
Integrates with the libc++ lit suite for language-support ABI/runtime behavior; it is intended to run against the frozen C++03 header implementation while still covering ABI or compatibility behavior used by newer dialects where gated.

## Risks
- lit feature gating must stay aligned with platform, ABI, hardening, exception, and threading support.
- ABI-sensitive assertions may fail for intentional ABI toggles or platform-specific object layout.

## Test/Build Signals
This is a shell-lit test: success depends on the scripted compile/link/run commands completing as written. Assertion/static assertion count observed in the source: `2`.

Lit/source directives:
- // UNSUPPORTED: no-rtti
- // XFAIL: msvc
- // RUN: %{cxx} %s %{flags} %{compile_flags} -c -o %t.tu1.o -DTU1 -D_LIBCPP_TYPEINFO_COMPARISON_IMPLEMENTATION=1
- // RUN: %{cxx} %s %{flags} %{compile_flags} -c -o %t.tu2.o -DTU2 -D_LIBCPP_TYPEINFO_COMPARISON_IMPLEMENTATION=1
- // RUN: %{cxx} %s %{flags} %{compile_flags} -c -o %t.main.o -DMAIN -D_LIBCPP_TYPEINFO_COMPARISON_IMPLEMENTATION=1
- // RUN: %{cxx} %t.tu1.o %t.tu2.o %t.main.o %{flags} %{link_flags} -o %t.exe
- // RUN: %{exec} %t.exe
