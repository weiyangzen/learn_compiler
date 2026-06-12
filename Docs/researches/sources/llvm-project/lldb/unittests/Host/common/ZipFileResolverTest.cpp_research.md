# Research: sources/llvm-project/lldb/unittests/Host/common/ZipFileResolverTest.cpp

## Purpose
Checks shared-library path resolution when LLDB paths may point into zip archives or normal files.

## Important APIs and Data Structures
`ZipFileResolver`, `ZipFileDesc`, `GetInputFilePath`, `SubsystemRAII<FileSystem>`, and zip test fixtures.

Parsed source signals:
- Includes: `"lldb/Host/common/ZipFileResolver.h"`, `"TestingSupport/SubsystemRAII.h"`, `"TestingSupport/TestUtilities.h"`, `"gtest/gtest.h"`
- Local classes/structs: `ZipFileDesc`, `ZipFileResolverTest`
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `ZipFileResolverTest.ResolveSharedLibraryPathWithNormalFile`, `ZipFileResolverTest.ResolveSharedLibraryPathWithZipMissing`, `ZipFileResolverTest.ResolveSharedLibraryPathWithZipExisting`

## Control Flow
The fixture resolves paths for a normal file, a missing zip entry, and existing zip archives with and without extra fields.

The file has 92 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"lldb/Host/common/ZipFileResolver.h"`, `"TestingSupport/SubsystemRAII.h"`, `"TestingSupport/TestUtilities.h"`, `"gtest/gtest.h"`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Supports symbol and module discovery for artifacts packaged inside zip files.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
Zip fixture staging and path syntax are critical. Archive-layout changes can make resolution failures look like resolver regressions.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Runs under `HostCommonTests` with `zip-test.zip` and `zip-test-no-extras.zip` staged by CMake.

Primary verification signal from this file: `ZipFileResolverTest.ResolveSharedLibraryPathWithNormalFile`, `ZipFileResolverTest.ResolveSharedLibraryPathWithZipMissing`, `ZipFileResolverTest.ResolveSharedLibraryPathWithZipExisting`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
