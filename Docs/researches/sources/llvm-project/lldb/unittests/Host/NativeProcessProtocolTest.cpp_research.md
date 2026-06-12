# Research: sources/llvm-project/lldb/unittests/Host/NativeProcessProtocolTest.cpp

## Purpose
Validates breakpoint patching, trap restoration, and memory string-reading helpers in `NativeProcessProtocol` using testing fakes rather than a real inferior process.

## Important APIs and Data Structures
`NativeProcessProtocol`, native process test utilities, software breakpoint insertion/removal, memory read/write hooks, `ReadMemoryWithoutTrap`, and `ReadCStringFromMemory`.

Parsed source signals:
- Includes: `"TestingSupport/Host/NativeProcessTestUtils.h"`, `"lldb/Host/common/NativeProcessProtocol.h"`, `"llvm/Support/Process.h"`, `"llvm/Testing/Support/Error.h"`, `"gmock/gmock.h"`
- Local classes/structs: No local classes or structs.
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `NativeProcessProtocolTest.SetBreakpoint`, `NativeProcessProtocolTest.SetBreakpointFailRead`, `NativeProcessProtocolTest.SetBreakpointFailWrite`, `NativeProcessProtocolTest.SetBreakpointFailVerify`, `NativeProcessProtocolTest.RemoveSoftwareBreakpoint`, `NativeProcessProtocolTest.RemoveSoftwareBreakpointMemoryError`, `NativeProcessProtocolTest.ReadMemoryWithoutTrap`, `NativeProcessProtocolTest.ReadCStringFromMemory`, `NativeProcessProtocolTest.ReadCStringFromMemory_MaxSize`, `NativeProcessProtocolTest.ReadCStringFromMemory_CrossPageBoundary`

## Control Flow
Each test configures a fake native process memory image and expectations, calls breakpoint or memory helper APIs, then verifies memory contents, error paths, and trap-byte handling. C-string tests cover maximum sizes and page-boundary behavior.

The file has 240 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"TestingSupport/Host/NativeProcessTestUtils.h"`, `"lldb/Host/common/NativeProcessProtocol.h"`, `"llvm/Support/Process.h"`, `"llvm/Testing/Support/Error.h"`, `"gmock/gmock.h"`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Connects the native process abstraction to platform process plugins that rely on shared breakpoint and memory code.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
Breakpoint byte sequences and verification behavior are architecture-sensitive. Error injection must remain aligned with the fake process hooks or tests can stop covering real failure modes.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Plain GoogleTest/GMock unit tests with LLVM error matchers; failures point at native breakpoint state management or memory-read boundary handling.

Primary verification signal from this file: `NativeProcessProtocolTest.SetBreakpoint`, `NativeProcessProtocolTest.SetBreakpointFailRead`, `NativeProcessProtocolTest.SetBreakpointFailWrite`, `NativeProcessProtocolTest.SetBreakpointFailVerify`, `NativeProcessProtocolTest.RemoveSoftwareBreakpoint`, `NativeProcessProtocolTest.RemoveSoftwareBreakpointMemoryError`, `NativeProcessProtocolTest.ReadMemoryWithoutTrap`, `NativeProcessProtocolTest.ReadCStringFromMemory`, `NativeProcessProtocolTest.ReadCStringFromMemory_MaxSize`, `NativeProcessProtocolTest.ReadCStringFromMemory_CrossPageBoundary`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
