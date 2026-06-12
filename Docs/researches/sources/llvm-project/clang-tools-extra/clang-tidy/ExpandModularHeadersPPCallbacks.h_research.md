# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ExpandModularHeadersPPCallbacks.h

## Purpose
`ExpandModularHeadersPPCallbacks.h` declares the modular-header preprocessing adapter used by clang-tidy PP-callback checks.

## Important APIs/Data Structures
The main type is `clang::tooling::ExpandModularHeadersPPCallbacks`, deriving from `PPCallbacks`. Public APIs are its constructor, destructor, and `getPreprocessor()`. Private members include module handling, location parsing, a nested `FileRecorder`, and overrides for file/include/pragma/macro/conditional callbacks.

## Control Flow
A caller attaches this callback to the real preprocessor, then passes `getPreprocessor()` to checks that want expanded modular-header callbacks. Each callback advances the secondary non-modular preprocessor to keep callback emission aligned with real preprocessing progress.

## Dependencies
The header depends on Clang lexing/preprocessor types, header search options, compiler/module forward declarations, LLVM dense sets, and VFS overlay/in-memory filesystem forward declarations.

## Integration Points
It integrates with `ClangTidyCheck::registerPPCallbacks()` through the `ModuleExpanderPP` parameter and is enabled by `ClangTidyContext::canEnableModuleHeadersParsing()`.

## Risks
Consumers must not assume this exists unless modules and overlay filesystem support are enabled. The private override set is broad, so new PPCallbacks added upstream may need matching parse-forwarding if checks depend on them.

## Test/Build Signals
Build signals are successful override signatures against the Clang PPCallbacks API. Runtime signals are callbacks firing for modular and textual includes without breaking normal preprocessing.

