# Research: sources/llvm-project/libcxx/test/libcxx/Wnon_modular_include_in_module.compile.pass.cpp

## Purpose
This file compile-checks libc++ headers build under Apple Clang modules with non-modular include warnings enabled. It belongs to the libc++ test-suite infrastructure portion of the requested subset.

Source intent cues:
- This test ensures that libc++ supports being compiled with modules enabled and with
- -Wnon-modular-include-in-module. This effectively checks that we don't include any
- non-modular header from the library.
- Since most underlying platforms are not modularized properly, this test currently only
- works on Apple platforms.

## Important APIs/Data Structures
- the included headers are the main API surface exercised by this compile/runtime test.

Observed includes:
- `vector`

## Control Flow
The source is compile-oriented: declarations and template instantiations at namespace scope are enough to exercise the behavior under test.

## Dependencies
Included headers/local helpers: `vector`.
Lit directives and feature gates: `// REQUIRES: target={{.*}}-apple-{{.*}}` `// UNSUPPORTED: c++03` `// ADDITIONAL_COMPILE_FLAGS: -Wnon-modular-include-in-module -Wsystem-headers-in-module=std -fmodules -fcxx-modules`.

## Integration Points
Integrates with the libc++ lit suite for libc++ test-suite infrastructure; it is intended to run against the frozen C++03 header implementation while still covering ABI or compatibility behavior used by newer dialects where gated.

## Risks
- lit feature gating must stay aligned with platform, ABI, hardening, exception, and threading support.

## Test/Build Signals
This is a compile-only pass test: success means the translation unit compiles under the listed lit constraints. Assertion/static assertion count observed in the source: `0`.

Lit/source directives:
- // REQUIRES: target={{.*}}-apple-{{.*}}
- // UNSUPPORTED: c++03
- // ADDITIONAL_COMPILE_FLAGS: -Wnon-modular-include-in-module -Wsystem-headers-in-module=std -fmodules -fcxx-modules
