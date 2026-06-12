# Research: sources/llvm-project/lldb/unittests/Interpreter/TestCompletion.cpp

## Purpose
Tests filesystem and username completion behavior in `CommandCompletions`.

## Important APIs and Data Structures
`CommandCompletions`, `StringList`, `TildeExpressionResolver`, `MockTildeExpressionResolver`, `FileSystem`, LLVM filesystem/path utilities, and test temporary directories.

Parsed source signals:
- Includes: `"lldb/Host/FileSystem.h"`, `"lldb/Interpreter/CommandCompletions.h"`, `"lldb/Utility/StringList.h"`, `"lldb/Utility/TildeExpressionResolver.h"`, `"gmock/gmock.h"`, `"gtest/gtest.h"`, `"TestingSupport/MockTildeExpressionResolver.h"`, `"TestingSupport/SubsystemRAII.h"`, `"TestingSupport/TestUtilities.h"`, `"llvm/ADT/SmallString.h"`, `"llvm/Support/FileSystem.h"`, `"llvm/Support/Path.h"`, `"llvm/Support/raw_ostream.h"`
- Local classes/structs: `CompletionTest`
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `CompletionTest.DirCompletionAbsolute`, `CompletionTest.FileCompletionAbsolute`, `CompletionTest.DirCompletionUsername`

## Control Flow
The fixture creates temporary directories/files and mock tilde users. Tests request directory, file, and username completions and compare candidate lists plus completion modes.

The file has 273 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"lldb/Host/FileSystem.h"`, `"lldb/Interpreter/CommandCompletions.h"`, `"lldb/Utility/StringList.h"`, `"lldb/Utility/TildeExpressionResolver.h"`, `"gmock/gmock.h"`, `"gtest/gtest.h"`, `"TestingSupport/MockTildeExpressionResolver.h"`, `"TestingSupport/SubsystemRAII.h"`, `"TestingSupport/TestUtilities.h"`, `"llvm/ADT/SmallString.h"`, `"llvm/Support/FileSystem.h"`, `"llvm/Support/Path.h"`, `"llvm/Support/raw_ostream.h"`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Covers interactive command-line completion for paths and user-home expressions.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
Filesystem case-sensitivity, separators, tilde expansion, and temporary-directory cleanup can affect results.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
GoogleTest/GMock in `InterpreterTests`; failures point at completion candidate generation or path normalization.

Primary verification signal from this file: `CompletionTest.DirCompletionAbsolute`, `CompletionTest.FileCompletionAbsolute`, `CompletionTest.DirCompletionUsername`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
