# Research: sources/llvm-project/lldb/include/lldb/Host/common/ZipFileResolver.h

## Purpose
Declares helpers for resolving files embedded inside zip/APK-style containers, especially shared libraries.

## Important APIs and Data Structures
`ZipFileResolver` defines `FileKind` and `ResolveSharedLibraryPath`, returning the outer file path plus offset and size for an embedded shared object.

## Control Flow
Given a `FileSpec`, the resolver identifies whether the path refers to a zip-contained object, finds the embedded file entry, and reports the byte range that consumers can map or extract.

## Dependencies
Depends on LLDB private file/path types and offset typedefs.

## Integration Points
Integrates module loading and Android/APK library discovery with code that expects a concrete file path plus offset/size.

## Risks
Archive path syntax, compression modes, and offset validity are easy to mis-handle. Consumers must verify size/offset before mapping and treat unsupported archive forms as resolution failures.

## Test/Build Signals
Signals include module-loading tests for zipped shared libraries, Android platform tests, and build coverage for host common utilities.
