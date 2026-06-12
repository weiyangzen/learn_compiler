# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_redefine_builtins.h

## Purpose
Prevents accidental use of selected compiler builtins and C++ standard library facilities in sanitizer runtime source files unless explicitly opted out.

## Important APIs/Data Structures
- Macro redirections redefine builtin names to invalid sanitizer-prefixed identifiers.
- `Define_SANITIZER_COMMON_NO_REDEFINE_BUILTINS_in_cpp_file` and `std` aliases create compile-time traps for STL names.
- `SANITIZER_COMMON_NO_REDEFINE_BUILTINS` is the opt-out gate.

## Control Flow
When included without the opt-out macro, the preprocessor rewrites forbidden builtins/STL names so use causes compilation failure. Files that genuinely need those names define the opt-out before inclusion.

## Dependencies
Depends only on preprocessor behavior and a C++ namespace declaration. It is intentionally lightweight and policy-oriented.

## Integration Points
Included by sanitizer runtime builds to enforce internal libc/allocator discipline and avoid dependencies that may be unsafe inside interceptors or low-level runtime code.

## Risks
Overbroad macro redefinition can break legitimate code or diagnostics if included in the wrong context. New compiler builtins or STL aliases may need to be added as runtime policy evolves.

## Test/Build Signals
These files are gated by `sanitizer_platform.h` feature macros and are normally exercised by compiler-rt sanitizer runtime builds plus platform-specific sanitizer tests rather than by a standalone target. Useful signals are successful compiler-rt builds for the relevant OS/architecture, sanitizer lit tests that print stack traces or module maps, and any tests that force symbolization, leak checking, or fork handling. The main signal is compile failure on forbidden API use and successful builds for files that define the opt-out intentionally.
