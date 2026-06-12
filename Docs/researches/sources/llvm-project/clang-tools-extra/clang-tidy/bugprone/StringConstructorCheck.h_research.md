# Research: sources/llvm-project/clang-tools-extra/clang-tidy/bugprone/StringConstructorCheck.h

## Purpose
Detects suspicious `std::basic_string` construction, including swapped fill parameters, negative or overly large lengths/positions, literal length overflows, and construction from null pointers. This header is the declaration boundary for that behavior.

## Important APIs/Data Structures
`StringConstructorCheck` stores `WarnOnLargeLength`, `LargeLengthThreshold`, configured `StringNames`, and whether `bugprone-stringview-nullptr` is enabled; it defines an integer threshold matcher. Header-level state and overrides are the important API surface. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StringConstructorCheck`.

## Control Flow
Runtime control flow is implemented in the corresponding `.cpp`; this header fixes which hooks clang-tidy may call, such as constructors, `storeOptions`, `registerMatchers`, `check`, traversal-kind, and language-version overrides when declared.

## Dependencies
Depends primarily on the local clang-tidy base header included by this declaration and the forward-declared AST matcher types used by the virtual method signatures. Includes visible here: `../ClangTidyCheck.h`. Declared classes include `StringConstructorCheck`.

## Integration Points
This declaration is consumed by the check registration code elsewhere in clang-tidy and by its corresponding implementation file. It keeps option/state members private to the check class where present.

## Risks
Header changes can break the check ABI within clang-tools-extra or desynchronize the `.cpp` implementation. Configured string type names must match project aliases; large-length thresholds are heuristic; constructor overload resolution can make source-level intent ambiguous.

## Test/Build Signals
Build signals are constructor/override signature consistency, include completeness, and successful linkage with the corresponding implementation. Signals include option serialization, default string names, large threshold handling, null diagnostics, and distinct matcher bindings for each constructor pattern.
