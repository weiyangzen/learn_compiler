# Research: sources/llvm-project/clang-tools-extra/clang-tidy/altera/KernelNameRestrictionCheck.cpp

## Purpose
warns about restricted OpenCL kernel source filenames in the main file or includes.

## Important APIs/Data Structures
- `KernelNameRestrictionPPCallbacks : PPCallbacks`
- `IncludeDirective`
- `KernelNameRestrictionPPCallbacks`
- `KernelNameRestrictionCheck::registerPPCallbacks`
- `KernelNameRestrictionPPCallbacks::InclusionDirective`
- `KernelNameRestrictionPPCallbacks::fileNameIsRestricted`
- `KernelNameRestrictionPPCallbacks::EndOfMainFile`

Diagnostics and rewrite messages:
- `compiling '%0' may cause additional compilation errors due`
- `including '%0' may cause additional compilation errors due`

## Control Flow
The check registers preprocessor callbacks, records preprocessing events such as include directives or macro names, then emits diagnostics once enough source-manager context is available.

## Dependencies
Direct includes: `"KernelNameRestrictionCheck.h"`, `"clang/Frontend/CompilerInstance.h"`, `"clang/Lex/PPCallbacks.h"`, `"clang/Lex/Preprocessor.h"`, `<vector>`.

## Integration Points
Compiled into the `altera` clang-tidy module, registered by that module, and exercised by clang-tidy through the standard check lifecycle.

## Risks
matcher precision is the main risk: broad patterns cause noise and narrow patterns miss real cases.

## Test/Build Signals
Build signal: the owning module compiles and the check class links through its factory registration. Test signal: a lit test invoking `altera-kernel-name-restriction` should cover positive matches, negative matches, and diagnostic wording.
