# Research: sources/llvm-project/lldb/unittests/Utility/SupportFileTest.cpp

## Purpose
Checks SupportFile construction, file spec/checksum storage, and equality modes.

## Important APIs/Data Structures
SupportFile, FileSpec, Checksum, llvm::MD5::MD5Result, SupportFile::eEqualFileSpec, eEqualChecksum, eEqualUUID.

## Control Flow
The tests build default and populated SupportFile values, then compare objects with matching/different paths and checksums under individual and combined equality flags. A helper also verifies equality symmetry.

## Dependencies
Depends on lldb/Utility/SupportFile.h, FileSpec, Checksum, and gtest.

## Integration Points
SupportFile represents auxiliary source/debug files and their identity; equality semantics affect lookup, caching, and debug info correlation.

## Risks
The UUID equality flag participates in combined masks even though these fixtures focus on file spec and checksum. Changing mask semantics can silently alter higher-level file matching.

## Test/Build Signals
Focused utility gtests provide constructor and equality truth-table coverage.
