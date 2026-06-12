# Research: sources/llvm-project/clang-tools-extra/clang-tidy/cppcoreguidelines/InterfacesGlobalInitCheck.h

## Purpose
Declares the check for static initialization order hazards in interfaces/global variables.

## Important APIs/data structures
The stateless class overrides matcher registration and diagnostics.

## Control flow
The implementation supplies global-variable matching and source-order suppression.

## Dependencies
Depends on clang-tidy base APIs.

## Integration points
Included by implementation and module registration.

## Risks
No configuration is exposed for project-specific initialization idioms.

## Test/build signals
Build coverage comes from the implementation and module; tests should verify diagnostics on global initializers.

## Additional scope note
With no stored options, the check exposes a fixed interpretation of the guideline: global initializer dependencies are always suspicious unless the implementation can prove an earlier definition. The absence of options means suppressions must happen through normal clang-tidy configuration rather than per-check tuning; this should be reflected in tests and documentation.
