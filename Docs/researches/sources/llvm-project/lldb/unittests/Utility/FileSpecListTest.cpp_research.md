# Research: sources/llvm-project/lldb/unittests/Utility/FileSpecListTest.cpp

## Purpose
Tests support-file matching across absolute, relative, basename-only, POSIX/Windows paths, symlink realpath prefixes, and list append behavior.

## Important APIs/Data Structures
Uses `FileSpec`, `FileSpecList`, `SupportFileList`, `RealpathPrefixes`, and local `MockSymlinkFileSystem`. Main APIs are `Append`, `FindCompatibleIndex`, `GetSize`, and `GetFileSpecAtIndex`.

## Control Flow
Initial tests build ordered support lists and query from different start indexes, verifying suffix matches only on directory boundaries. Symlink tests construct a mock VFS and prefix list, then test absolute, root, relative, partial-breakpoint, mismatched-basename, no-prefix, and same-file cases. Append tests check list concatenation, including duplicates and empty lists.

## Dependencies
Depends on `MockSymlinkFileSystem.h`, `FileSpecList.h`, `RealpathPrefixes.h`, and GTest.

## Integration Points
Supports source lookup, breakpoint resolution, and debug-info support-file matching.

## Risks
Directory-boundary matching avoids false positives like `asrc/main.cpp`. Symlink resolution must not match only by basename or string-prefix fragments.

## Test/Build Signals
Included in `UtilityTests`; failures point to source-file matching, path style, or realpath-prefix regressions.
