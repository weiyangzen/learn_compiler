# Research: sources/llvm-project/bolt/lib/RuntimeLibs/RuntimeLibrary.cpp

## Purpose
This file implements the common runtime-library loading support used by BOLT runtime features. It resolves a runtime library path from a user-supplied name, the executing tool location, or the install lib directory, then loads archive, relocatable ELF, or shared ELF objects into a `BOLTLinker`.

## Important APIs/Data Structures
`RuntimeLibrary::getLibPathByToolPath()` derives a sibling `lib${LLVM_LIBDIR_SUFFIX}` directory from the BOLT tool path, handles one extra nested `bin` level, and follows tool symlinks when the first lookup fails. `RuntimeLibrary::getLibPathByInstalled()` builds a path from `CMAKE_INSTALL_FULL_LIBDIR`. `RuntimeLibrary::getLibPath()` is the public resolver that accepts an explicit existing path first, then falls back to tool-relative and installed paths. `RuntimeLibrary::loadLibrary()` accepts a `BOLTLinker`, a library path, and a `BOLTLinker::SectionsMapper` callback used while loading object sections.

The implementation relies on LLVM support types such as `MemoryBuffer`, `file_magic`, `object::Archive`, `object::ObjectFile`, `ErrorOr`, and `SmallString`.

## Control Flow
Library lookup first checks whether `LibFileName` already names an existing file. If not, `getLibPathByToolPath()` walks from the tool path to a lib directory and appends the library filename. If that path is missing and the tool is a symlink, it resolves the symlink target and recursively restarts lookup from the target path. If the tool-relative lookup fails, `getLibPath()` checks the configured install lib directory and otherwise terminates with a BOLT error.

Loading opens the file as a memory buffer and classifies it by magic bytes. Archives are iterated child-by-child and each object child is passed to `Linker.loadObject()`. ELF relocatable and shared-object inputs are converted to an `ObjectFile` and loaded directly. Unknown formats terminate the process.

## Dependencies
The file depends on `bolt/Core/Linker.h` for object loading, `bolt/RuntimeLibs/RuntimeLibrary.h` for the class contract, `bolt/RuntimeLibs/RuntimeLibraryVariables.inc` for install-time path variables, and `bolt/Utils/Utils.h` for error helpers. LLVM dependencies provide path manipulation, filesystem checks, program lookup, magic detection, archive parsing, and object-file creation.

## Integration Points
Concrete runtime libraries, such as instrumentation and hugify runtime support, call `getLibPath()` and `loadLibrary()` instead of duplicating discovery and object loading logic. The `SectionsMapper` hook allows each runtime feature to decide how incoming sections are mapped into the rewritten binary. The path rules encode the expected BOLT installation layout, so this file sits at the boundary between command-line tooling, installed runtime archives, and the linker.

## Risks
Most failures call `exit(1)`, so callers cannot recover or report multiple diagnostics. `getLibPathByToolPath()` emits an error and exits before `getLibPath()` can try the installed fallback in some missing-file cases, which makes lookup order behavior important. Archive loading silently ignores non-object archive children. Symlink handling depends on `findProgramByName()` after `real_path()`, which may be surprising for non-standard launch paths. Only archives and ELF object/shared-object formats are accepted.

## Test/Build Signals
Build coverage comes from compiling BOLT runtime library support and linking code that uses `RuntimeLibrary`. Useful runtime tests exercise explicit `-runtime-*` library paths, installed-layout discovery, symlinked BOLT executables, static archives with multiple children, relocatable ELF objects, and malformed or missing library files. Diagnostics beginning with `BOLT-ERROR: library not found` or `BOLT-ERROR: unrecognized library format` are the key negative signals.
