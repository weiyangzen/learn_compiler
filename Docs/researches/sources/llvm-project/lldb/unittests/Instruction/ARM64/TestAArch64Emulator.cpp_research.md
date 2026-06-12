# Research: sources/llvm-project/lldb/unittests/Instruction/ARM64/TestAArch64Emulator.cpp

## Purpose
Validates ARM64 instruction-emulation edge cases including overflow behavior and automatic program-counter advancement.

## Important APIs and Data Structures
`EmulateInstructionARM64`, `Arch64EmulatorTester`, ARM64 POSIX register info, `RegisterValue`, `Disassembler`, and execution-context callbacks.

Parsed source signals:
- Includes: `"gtest/gtest.h"`, `"lldb/Core/Address.h"`, `"lldb/Core/Disassembler.h"`, `"lldb/Target/ExecutionContext.h"`, `"lldb/Utility/ArchSpec.h"`, `"lldb/Utility/RegisterValue.h"`, `"Plugins/Instruction/ARM64/EmulateInstructionARM64.h"`, `"Plugins/Process/Utility/RegisterInfoPOSIX_arm64.h"`, `"Plugins/Process/Utility/lldb-arm64-register-enums.h"`
- Local classes/structs: `Arch64EmulatorTester`, `TestAArch64Emulator`
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `TestAArch64Emulator.TestOverflow`, `TestAArch64Emulator.TestAutoAdvancePC`

## Control Flow
A tester subclass supplies fake register callbacks and architecture setup. Tests execute selected AArch64 instructions and assert register/PC results.

The file has 180 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"gtest/gtest.h"`, `"lldb/Core/Address.h"`, `"lldb/Core/Disassembler.h"`, `"lldb/Target/ExecutionContext.h"`, `"lldb/Utility/ArchSpec.h"`, `"lldb/Utility/RegisterValue.h"`, `"Plugins/Instruction/ARM64/EmulateInstructionARM64.h"`, `"Plugins/Process/Utility/RegisterInfoPOSIX_arm64.h"`, `"Plugins/Process/Utility/lldb-arm64-register-enums.h"`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Protects ARM64 instruction emulation used by stepping and unwind analysis.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
PC advancement and overflow semantics are architectural details; small emulator changes can break stepping correctness.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Built into `EmulatorTests` with the ARM64 instruction plugin and process utility register definitions.

Primary verification signal from this file: `TestAArch64Emulator.TestOverflow`, `TestAArch64Emulator.TestAutoAdvancePC`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
