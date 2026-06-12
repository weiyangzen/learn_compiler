# Research: sources/llvm-project/cmake/Modules/EnableLanguageNolink.cmake

## Purpose
This CMake module defines `llvm_enable_language_nolink`, a wrapper around `enable_language` that disables linking during compiler sanity checks. It is useful while bootstrapping incomplete toolchains.

## Important APIs/data structures
- Macro: `llvm_enable_language_nolink(...)`.
- Temporarily modifies `CMAKE_TRY_COMPILE_TARGET_TYPE` to `STATIC_LIBRARY`.
- Forwards all macro arguments to `enable_language(${ARGV})`.

## Control flow
- Saves the current `CMAKE_TRY_COMPILE_TARGET_TYPE`.
- Sets try-compile target type to static library so CMake compiler checks compile but do not link.
- Calls `enable_language` for the requested languages.
- Restores and unsets the temporary saved variable.

## Dependencies
- Depends on CMake's `enable_language` and try-compile behavior.
- Depends on dynamic CMake scoping semantics for macro variables.

## Integration points
- Used by LLVM/runtimes configuration paths that need to enable a language before a working linker or runtime libraries exist.
- Integrates with cross-compilation and bootstrap toolchain flows.

## Risks
- Because it is a macro, variable changes occur in caller scope; the save/restore sequence must remain correct.
- It bypasses link-time sanity checks, so a compiler can be accepted even if linking would later fail.
- Any early return or fatal error inside `enable_language` prevents restoration.

## Test/build signals
- Configure signal: languages enable successfully in bootstrap contexts where normal linker checks would fail.
- Build signal: later actual targets still link, proving the no-link compiler check did not mask a real toolchain issue.
