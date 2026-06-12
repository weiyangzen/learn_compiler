# Research: sources/llvm-project/libc/include/fenv.yaml

## Purpose
This YAML manifest describes the generated llvm-libc public header `fenv.h`.

## Important APIs/Data Structures
It declares standards `stdc`, types `fenv_t`, `fexcept_t`, functions `feclearexcept`, `fedisableexcept`, `feenableexcept`, `fegetenv`, `fegetexcept`, `fegetexceptflag`, `fegetround`, `feholdexcept`, `feraiseexcept`, `fesetenv`, `fesetexcept`, `fesetexceptflag`, objects none declared directly, macros/enums `FE_ALL_EXCEPT`, `FE_DIVBYZERO`, `FE_INEXACT`, `FE_INVALID`, `FE_OVERFLOW`, `FE_UNDERFLOW`, `FE_DOWNWARD`, `FE_TONEAREST`, `FE_TOWARDZERO`, `FE_UPWARD`, `FE_DFL_ENV`. Header template: `default generated template`.

## Control Flow
During CMake configuration, `add_header_macro`/`add_gen_header` consumes this manifest, combines it with any template, and emits a public header containing the listed declarations gated by standards metadata.

## Dependencies
Dependencies are not encoded directly as C/C++ includes here; they are provided by the surrounding `include/CMakeLists.txt` target for the same header and by any template named in `header_template`.

## Integration Points
The manifest is part of llvm-libc's generated-header pipeline, bridging declarative API metadata with concrete installed headers used by libc clients and implementation code.

## Risks
Manifest drift can omit declarations, attach them to the wrong standard, or require CMake dependencies that are not listed in the build file. Template-backed headers must keep placeholders aligned with generated public API insertion points.

## Test/Build Signals
Successful generated-header build is the first signal. Header tests should include the produced header under the intended standards modes and compile references to representative listed functions, types, macros, and objects.
