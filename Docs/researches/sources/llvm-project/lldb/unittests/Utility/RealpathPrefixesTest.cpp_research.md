# Research: sources/llvm-project/lldb/unittests/Utility/RealpathPrefixesTest.cpp

## Purpose
Tests symlink resolution through configured realpath prefixes for POSIX, Windows, relative, absolute, normalized, matching, and mismatching prefixes.

## Important APIs/Data Structures
Uses `RealpathPrefixes`, `FileSpecList`, `FileSpec`, and `MockSymlinkFileSystem`. Main API is `ResolveSymlinks` returning `std::optional<FileSpec>`.

## Control Flow
Each test prepares a mock VFS with one symlink mapping, builds a prefix list, constructs `RealpathPrefixes`, and calls `ResolveSymlinks`. Cases include absolute prefix, relative prefix, Windows case-insensitive matching, interleaved matching/mismatching prefixes, normalized complex prefix, no matching prefix, and a realpath with no symlink mapping.

## Dependencies
Depends on `MockSymlinkFileSystem.h`, `FileSpecList.h`, `RealpathPrefixes.h`, and GTest.

## Integration Points
Supports source path canonicalization and symlink-aware matching in support-file lists and breakpoint resolution.

## Risks
Prefix matching must be path-aware, normalized, and case-insensitive for Windows-style paths. Non-symlink paths should return `std::nullopt`, not the original path.

## Test/Build Signals
Part of `UtilityTests`; failures indicate realpath prefix filtering or path-style matching changed.
