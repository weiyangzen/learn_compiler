# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/sanitizer_symbolizer_posix_libcdep.cpp

## Purpose
Implements POSIX-dependent sanitizer symbolizer plumbing: demangling, external symbolizer subprocess startup, `addr2line` pooling, weak internal symbolizer hooks, and platform symbolizer tool selection.

## Important APIs and Data Structures
Key APIs include `DemangleCXXABI`, `DemangleSwift`, `DemangleSwiftAndCXX`, `SymbolizerProcess::StartSymbolizerSubprocess`, `Addr2LineProcess`, `Addr2LinePool`, `InternalSymbolizer`, `ChooseExternalSymbolizer`, `ChooseSymbolizerTools`, `Symbolizer::PlatformInit`, and `Symbolizer::LateInitialize`. Data structures include per-module `Addr2LineProcess` instances stored in `InternalMmapVector`, a fixed internal symbolizer buffer, and inherited pipe file descriptors.

## Control Flow
Late initialization creates the symbolizer singleton and initializes the Swift demangler before symbolication-time use. Tool selection first respects `symbolize`, optionally adds markup, then prefers weak internal hooks, libbacktrace, external tools, and finally Darwin `dladdr`. External process startup verifies the path, builds argv, creates high-numbered pipes, launches either with Apple `posix_spawn` support or generic subprocess creation, and checks that the child is alive. `Addr2LinePool` selects or creates a per-module process and sends the target offset plus a dummy terminator offset.

## Dependencies
The file is compiled under `SANITIZER_POSIX` and uses POSIX headers for dynamic loading, pipes, process management, and wait logic. It depends on common flags, file helpers, Linux/POSIX process helpers, process maps, symbolizer internals, libbacktrace integration, and the Apple symbolizer header.

## Integration Points
This is the main POSIX implementation behind `Symbolizer::GetOrInit`. It integrates with sanitizer flags such as `external_symbolizer_path`, `allow_addr2line`, `demangle`, `symbolize_inline_frames`, `enable_symbolizer_markup`, and build options such as `SANITIZER_DISABLE_SYMBOLIZER_PATH_SEARCH`. It consumes weak `__sanitizer_symbolize_*` hooks when linked by an internal symbolizer provider.

## Risks
Subprocess startup is sensitive to file descriptor inheritance, closed stdio descriptors, path substitution, sandboxing, and child process availability. The demanglers intentionally leak returned allocations. Tool ordering affects report quality and suppressions; returning after internal or libbacktrace tools prevents later external tools from being tried for a symbolized PC. `addr2line` output trimming relies on a dummy terminator protocol.

## Test and Build Signals
Useful signals include POSIX sanitizer reports with internal symbolizer, libbacktrace, `llvm-symbolizer`, `addr2line`, no external symbolizer, and invalid `external_symbolizer_path`. Apple tests should verify `atos` discovery and Swift demangler initialization. Build variants should cover weak-hook and no-weak-hook configurations.
