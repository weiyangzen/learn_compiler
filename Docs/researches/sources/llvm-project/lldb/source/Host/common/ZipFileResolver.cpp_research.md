# Research: sources/llvm-project/lldb/source/Host/common/ZipFileResolver.cpp

## Purpose
Resolves shared-library paths that may point inside APK/zip archives, a layout used by Android bionic for `zip_path!/so_path` shared objects.

## Important APIs/Data Structures
- `ZipFileResolver::ResolveSharedLibraryPath` is the single exported implementation.
- Outputs include `FileKind`, host `file_path`, `so_file_offset`, and `so_file_size`.
- `FileKind::eFileKindNormal` and `eFileKindZip` distinguish normal files from archive-contained libraries.

## Control Flow
The function converts the `FileSpec` to a path and searches for `!/` or, on Windows, `!\`. If no separator exists, it returns the original path with zero offset and size. If a separator exists, it splits zip path and inner `.so` path, normalizes Windows separators for zip lookup, loads the zip file into a data buffer, and asks `ZipFile::Find` for the inner file offset and size.

## Dependencies
Depends on LLDB `FileSystem`, `DataBuffer`, `FileSpec`, and `ZipFile` utilities plus LLVM support string literals.

## Integration Points
Used by module/shared-library loading code that needs to map an apparent library path to an outer file plus byte range. This lets LLDB inspect libraries embedded in APKs without extracting them first.

## Risks
The whole zip file is buffered based on `GetByteSize`, which can be expensive for large APKs. Failure to find the inner path returns false with no detailed status. Separator parsing assumes the first separator is the archive boundary.

## Test/Build Signals
Tests should cover normal paths, POSIX zip separators, Windows zip separators, missing inner entries, and returned offsets/sizes for known zip contents. Android-style APK module loading is the main integration signal.
