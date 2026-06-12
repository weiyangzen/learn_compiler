# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/UnhandledExceptionAtNewCheck.h

## Purpose
Declares the check that flags possible unhandled allocation failure from `new` in non-throwing C++ functions.

## Important APIs/data structures
The class overrides C++/exception language gating, matcher registration, and diagnostics.

## Control flow
Construction is explicit but stateless; the implementation performs all exception-handler matching.

## Dependencies
Depends on `../ClangTidyCheck.h` and C++ exception language options.

## Integration points
Paired with the `.cpp` implementation; check registration is external to the listed subset.

## Risks
No options are exposed to tune which exception types or functions are considered safe.

## Test/build signals
Build coverage comes from the implementation; tests require C++ with exceptions enabled.

## Additional scope note
The constructor is out-of-line even though there is no visible state, so module construction and language gating are the main API contracts supplied by this header.
