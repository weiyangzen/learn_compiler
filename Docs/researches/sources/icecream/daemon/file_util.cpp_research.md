# Research: sources/icecream/daemon/file_util.cpp

## Purpose
This file provides small filesystem/path manipulation helpers for the daemon. The functions are generic rather than Icecream-protocol-specific, supporting path splitting, relative-path derivation, canonicalization, recursive directory creation, and recursive deletion.

## Important APIs/Data Structures
The exported helpers are `split()`, `get_relative_path()`, `get_canonicalized_path()`, `mkpath()`, and `rmpath()`. The implementations mostly operate on `std::vector<std::string>` path component lists and recurse over the filesystem with `DIR*`, `readdir`, `stat`, `unlink`, and `rmdir`.

## Control Flow
`split()` tokenizes a string by delimiter while dropping empty segments, `get_relative_path()` finds the shared prefix between two absolute paths and emits enough `../` segments to reach the target, and `get_canonicalized_path()` removes `.` and collapses `..` components for absolute paths. `mkpath()` recursively creates missing parent directories when `mkdir()` returns `ENOENT`, while `rmpath()` recursively deletes all contents of a directory tree before removing the directory itself.

## Dependencies
This unit uses standard C and POSIX filesystem headers plus `file_util.h`. It is intentionally independent of the wider Icecream messaging and logging infrastructure.

## Integration Points
Other daemon code can use these helpers when it needs path normalization or directory tree management without pulling in heavier utilities. Even though this subset does not show every call site, the functions fit naturally with environment installation and cache management concerns.

## Risks
`rmpath()` and `mkpath()` are recursive and not hardened against symlink races or concurrent mutation, so they should be used only in trusted directory contexts. `get_canonicalized_path()` also performs purely lexical normalization rather than consulting the filesystem, which is correct for some uses but can be misleading if symlinks matter.

## Test/Build Signals
The source comments note Stack Overflow provenance for several helpers, but there are no direct tests or logging hooks in the file. Confidence therefore depends on integration tests or explicit unit tests elsewhere in the repository exercising these path cases.
