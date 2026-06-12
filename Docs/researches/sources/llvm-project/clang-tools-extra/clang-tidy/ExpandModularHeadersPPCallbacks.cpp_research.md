# Research: sources/llvm-project/clang-tools-extra/clang-tidy/ExpandModularHeadersPPCallbacks.cpp

## Purpose
`ExpandModularHeadersPPCallbacks.cpp` implements a PPCallbacks adapter that replays preprocessing with modules disabled so checks can receive callbacks from modular headers and their transitive includes.

## Important APIs/Data Structures
Important APIs/classes are `ExpandModularHeadersPPCallbacks`, nested `FileRecorder`, `getPreprocessor()`, `handleModuleFile()`, `parseToLocation()`, and many overridden PPCallbacks such as `FileChanged()`, `InclusionDirective()`, `EndOfMainFile()`, pragma callbacks, macro callbacks, and conditional callbacks.

## Control Flow
Construction pushes an in-memory filesystem onto the overlay, creates a diagnostic engine forwarding to the original client, disables modules in copied language options, constructs a separate `HeaderSearch` and `Preprocessor`, initializes it, and applies header search options. When module imports are seen, `handleModuleFile()` walks ASTReader module inputs and records needed files. `parseToLocation()` loads external source locations, copies loaded file buffers into the in-memory filesystem, starts lexing if needed, and lexes until the requested location. Most callbacks simply parse the secondary preprocessor up to their source location.

## Dependencies
It depends on CompilerInstance, SourceManager/FileManager, HeaderSearch, Preprocessor initialization, TargetInfo, ASTReader/module metadata, VFS overlay/in-memory filesystems, forwarding diagnostics, and LLVM debug support.

## Integration Points
This class is created from `ClangTidyASTConsumerFactory` when module header parsing is enabled, modules are active, and an overlay filesystem is available. Checks that register PP callbacks can use its preprocessor to observe modular header contents.

## Risks
The approach assumes code can still be parsed in non-modular mode. Missing loaded buffer data means some module input content cannot be replayed. Modulemap files are intentionally skipped. The implementation mutates the overlay filesystem and maintains a separate preprocessor whose state must track source locations from the main preprocessor.

## Test/Build Signals
Build signals include successful linkage with Clang lexing/serialization/frontend libraries. Runtime tests should exercise PP callback coverage for modular headers, no duplicate module processing via `VisitedModules`, and graceful behavior when buffers are unavailable.

