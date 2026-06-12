# Research: sources/llvm-project/lldb/unittests/Instruction/LoongArch/TestLoongArchEmulator.cpp

## Purpose
Tests LoongArch branch and jump instruction emulation for 64-bit targets, including conditional branch families and link-register updates.

## Important APIs and Data Structures
`EmulateInstructionLoongArch`, `LoongArch64EmulatorTester`, LoongArch register enums, POSIX register info, `DecodeAndExecute`, and branch-generation test macros.

Parsed source signals:
- Includes: `"lldb/Core/Address.h"`, `"lldb/Core/Disassembler.h"`, `"lldb/Core/PluginManager.h"`, `"lldb/Target/ExecutionContext.h"`, `"lldb/Utility/ArchSpec.h"`, `"lldb/Utility/RegisterValue.h"`, `"gtest/gtest.h"`, `"Plugins/Instruction/LoongArch/EmulateInstructionLoongArch.h"`, `"Plugins/Process/Utility/RegisterInfoPOSIX_loongarch64.h"`, `"Plugins/Process/Utility/lldb-loongarch-register-enums.h"`
- Local classes/structs: `LoongArch64EmulatorTester`
- Local test-generation macros: `GEN_BCOND_TEST`, `GEN_BZCOND_TEST`, `GEN_BCZCOND_TEST`
- Test cases or build targets: `LoongArch##bit##EmulatorTester.test##name##branched`, `LoongArch##bit##EmulatorTester.test##name##continued`, `LoongArch##bit##EmulatorTester.test##name##branched`, `LoongArch##bit##EmulatorTester.test##name##continued`, `LoongArch##bit##EmulatorTester.test##name##branched`, `LoongArch##bit##EmulatorTester.test##name##continued`, `LoongArch64EmulatorTester.testJIRL`, `LoongArch64EmulatorTester.testB`, `LoongArch64EmulatorTester.testBL`

## Control Flow
The tester sets fake registers and callbacks, encodes branch/jump cases, executes them, and verifies PC or destination register values. Macros generate branched and continued cases for comparison opcodes.

The file has 267 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"lldb/Core/Address.h"`, `"lldb/Core/Disassembler.h"`, `"lldb/Core/PluginManager.h"`, `"lldb/Target/ExecutionContext.h"`, `"lldb/Utility/ArchSpec.h"`, `"lldb/Utility/RegisterValue.h"`, `"gtest/gtest.h"`, `"Plugins/Instruction/LoongArch/EmulateInstructionLoongArch.h"`, `"Plugins/Process/Utility/RegisterInfoPOSIX_loongarch64.h"`, `"Plugins/Process/Utility/lldb-loongarch-register-enums.h"`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Covers LLDB's LoongArch instruction plugin used during stepping and control-flow analysis.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
Sign extension, offset scaling, and condition-code register handling are easy to regress in branch emulation.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Runs as part of `EmulatorTests`; failures isolate LoongArch emulator decode/execute semantics.

Primary verification signal from this file: `LoongArch##bit##EmulatorTester.test##name##branched`, `LoongArch##bit##EmulatorTester.test##name##continued`, `LoongArch##bit##EmulatorTester.test##name##branched`, `LoongArch##bit##EmulatorTester.test##name##continued`, `LoongArch##bit##EmulatorTester.test##name##branched`, `LoongArch##bit##EmulatorTester.test##name##continued`, `LoongArch64EmulatorTester.testJIRL`, `LoongArch64EmulatorTester.testB`, `LoongArch64EmulatorTester.testBL`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
