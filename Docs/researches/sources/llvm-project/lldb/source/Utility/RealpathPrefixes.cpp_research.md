# Research: sources/llvm-project/lldb/source/Utility/RealpathPrefixes.cpp

## Purpose
Implements selective symlink resolution for source/support files. `RealpathPrefixes` stores a list of path prefixes and resolves only files beneath those prefixes, avoiding broad filesystem realpath calls.

## Important APIs/Data Structures
The constructor accepts a `FileSpecList` and an LLVM virtual filesystem pointer, storing string paths in `m_prefixes`. `ResolveSymlinks(const FileSpec &)` returns an optional replacement `FileSpec` if the input is under a tracked prefix and `getRealPath` produces a different path.

## Control Flow
`ResolveSymlinks` exits early when no prefixes are configured. It checks each prefix with a path-aware prefix predicate that respects case sensitivity and path style. On a match, it records source-realpath statistics, logs the attempt, queries the virtual filesystem, and returns the resolved path only if it differs from the original.

## Dependencies
Depends on `FileSpec`, `FileSpecList`, LLDB logging/stat hooks, `llvm::vfs::FileSystem`, and LLVM path utilities.

## Integration Points
Source manager and debug-info support-file lookup can use this to normalize paths only where configured. The virtual filesystem parameter allows use with real filesystems or testing overlays.

## Risks
The prefix predicate must remain path-segment aware; a plain string prefix would incorrectly match sibling names such as `/foo/barbaz`. Failed realpath calls silently return no replacement. Case-sensitivity depends on the incoming `FileSpec`.

## Test/Build Signals
Tests should cover empty prefixes, exact-prefix matches, child-path matches, false string-prefix matches, case-sensitive and insensitive paths, VFS errors, unchanged realpaths, and changed realpaths. Logging/stat calls are secondary signals.
