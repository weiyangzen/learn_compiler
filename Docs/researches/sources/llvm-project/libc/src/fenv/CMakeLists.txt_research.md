# Research: sources/llvm-project/libc/src/fenv/CMakeLists.txt

## Purpose
Registers floating-point environment entrypoints.

## Important APIs/Data Structures
- `add_entrypoint_object` blocks cover exception flag manipulation, environment save/restore, rounding mode, and GNU exception-enable helpers, each with the relevant fenv headers and implementation dependencies.

## Control Flow
CMake declares each fenv operation independently so platform support can be linked through the named entrypoint objects.

## Dependencies
- CMake entrypoints: `fegetround`, `fesetround`, `feclearexcept`, `feraiseexcept`, `fetestexcept`, `fetestexceptflag`, `fegetenv`, `fesetenv`, `fegetexceptflag`, `fesetexcept`, `fesetexceptflag`, `feholdexcept`, `feupdateenv`, `feenableexcept`, `fedisableexcept`, `fegetexcept`.

## Integration Points
This manifest integrates public fenv APIs with shared floating-point environment support used by implementation files.

## Risks
- Floating-point environment behavior is architecture-sensitive; exception masks, rounding modes, and flag persistence require target-specific validation.

## Test/Build Signals
- Build signal is successful CMake configuration and target generation for every entrypoint named in this file.
- Runtime signal should come from libc unit tests or integration tests for the corresponding public API, especially boundary/error cases noted above.
