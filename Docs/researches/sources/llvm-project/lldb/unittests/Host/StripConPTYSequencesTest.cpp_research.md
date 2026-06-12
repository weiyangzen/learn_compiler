# Research: sources/llvm-project/lldb/unittests/Host/StripConPTYSequencesTest.cpp

## Purpose
Verifies Windows ConPTY escape-sequence filtering so debugger console output suppresses terminal-control noise while preserving inferior output.

## Important APIs and Data Structures
`StripConPTYSequences`, raw buffers, sequence length updates, and initialization/shutdown sequence recognition.

Parsed source signals:
- Includes: `"lldb/Host/windows/ConPTYUtils.h"`, `"gtest/gtest.h"`, `<cstring>`, `<string>`
- Local classes/structs: No local classes or structs.
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `StripConPTYSequencesTest.PassthroughPlainText`, `StripConPTYSequencesTest.EmptyInput`, `StripConPTYSequencesTest.StripCursorQuery`, `StripConPTYSequencesTest.StripWin32InputMode`, `StripConPTYSequencesTest.StripFocusEvents`, `StripConPTYSequencesTest.StripWindowTitle`, `StripConPTYSequencesTest.WindowTitleWithoutBEL`, `StripConPTYSequencesTest.StripSGRResetOnlyWhenInit`, `StripConPTYSequencesTest.StripShowCursorOnlyWhenInit`, `StripConPTYSequencesTest.AlwaysStripNonInitSequences`, `StripConPTYSequencesTest.PreserveUnrecognizedEscape`, `StripConPTYSequencesTest.TypicalConPTYInitBurst`, `StripConPTYSequencesTest.InitBurstWithInferiorOutput`, `StripConPTYSequencesTest.ShutdownSequences`, `StripConPTYSequencesTest.MultipleSequencesInterleaved`, `StripConPTYSequencesTest.PartialEscapeAtEnd`, `StripConPTYSequencesTest.LenUpdatedToZero`

## Control Flow
A helper passes strings through the stripper in initialization or normal mode. Tests cover plain text, empty input, cursor/focus/title/control sequences, interleaved output, partial escapes, and length mutation.

The file has 132 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"lldb/Host/windows/ConPTYUtils.h"`, `"gtest/gtest.h"`, `<cstring>`, `<string>`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Protects Windows host terminal integration where ConPTY emits setup/shutdown sequences around inferior I/O.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
Escape parsing is stateful and easy to over-strip. Preserving unrecognized or partial sequences is important for user output correctness.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
GoogleTest-only coverage of string transformations; failures point at ConPTY filtering behavior rather than platform runtime setup.

Primary verification signal from this file: `StripConPTYSequencesTest.PassthroughPlainText`, `StripConPTYSequencesTest.EmptyInput`, `StripConPTYSequencesTest.StripCursorQuery`, `StripConPTYSequencesTest.StripWin32InputMode`, `StripConPTYSequencesTest.StripFocusEvents`, `StripConPTYSequencesTest.StripWindowTitle`, `StripConPTYSequencesTest.WindowTitleWithoutBEL`, `StripConPTYSequencesTest.StripSGRResetOnlyWhenInit`, `StripConPTYSequencesTest.StripShowCursorOnlyWhenInit`, `StripConPTYSequencesTest.AlwaysStripNonInitSequences`, `StripConPTYSequencesTest.PreserveUnrecognizedEscape`, `StripConPTYSequencesTest.TypicalConPTYInitBurst`, `StripConPTYSequencesTest.InitBurstWithInferiorOutput`, `StripConPTYSequencesTest.ShutdownSequences`, `StripConPTYSequencesTest.MultipleSequencesInterleaved`, `StripConPTYSequencesTest.PartialEscapeAtEnd`, `StripConPTYSequencesTest.LenUpdatedToZero`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
