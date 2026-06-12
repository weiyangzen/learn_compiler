# Research: sources/llvm-project/lldb/unittests/TestingSupport/Host/PipeTestUtilities.h

## Purpose
This header defines a GoogleTest fixture for tests needing a pair of LLDB pipes.

## Important APIs/Data Structures
`PipePairTest` derives from `testing::Test` and owns two `lldb_private::Pipe` members, `input` and `output`.

## Control Flow
During `SetUp`, the fixture calls `CreateNew` on both pipes and asserts that both status objects convert to successful LLVM errors.

## Dependencies
The file depends on `lldb/Host/Pipe.h`, LLVM testing error matchers, and GoogleTest.

## Integration Points
Host and transport unit tests can inherit from `PipePairTest` to avoid repeating pipe creation and assertion boilerplate.

## Risks
The fixture does not define `TearDown`; it relies on `Pipe` destructors for cleanup. Tests requiring connected pipe semantics still need to wire read/write ends correctly.

## Test/Build Signals
Failures in `SetUp` indicate host pipe creation is unavailable or broken on the current platform.
