# Research: sources/llvm-project/lldb/unittests/Instruction/RISCV/TestRISCVEmulator.cpp

## Purpose
Provides broad RISCV instruction-emulator coverage for jumps, branches, compressed decode, integer arithmetic, atomics, floating-point operations, conversions, loads/stores, register moves, and register-info lookup.

## Important APIs and Data Structures
`EmulateInstructionRISCV`, `RISCVEmulatorTester`, `RegisterInfoPOSIX_riscv32`, `RegisterInfoPOSIX_riscv64`, RISCV register enums, `Decode`, `Execute`, memory/register callbacks, `APFloat`, and encoder/helper structs.

Parsed source signals:
- Includes: `"gtest/gtest.h"`, `"lldb/Core/Address.h"`, `"lldb/Core/Disassembler.h"`, `"lldb/Core/PluginManager.h"`, `"lldb/Target/ExecutionContext.h"`, `"lldb/Utility/ArchSpec.h"`, `"lldb/Utility/RegisterValue.h"`, `"Plugins/Instruction/RISCV/EmulateInstructionRISCV.h"`, `"Plugins/Process/Utility/RegisterInfoPOSIX_riscv32.h"`, `"Plugins/Process/Utility/RegisterInfoPOSIX_riscv64.h"`, `"Plugins/Process/Utility/lldb-riscv-register-enums.h"`
- Local classes/structs: `RISCVEmulatorTester`, `TestDecode`, `RISCVEmulatorTester32`, `TestData`, `FCVTInst`
- Local test-generation macros: `GEN_BRANCH_TEST`
- Test cases or build targets: `RISCVEmulatorTester.testJAL`, `RISCVEmulatorTester.testJALR`, `RISCVEmulatorTester.test##name##Branched`, `RISCVEmulatorTester.test##name##Continued`, `RISCVEmulatorTester.TestAtomicSequence`, `RISCVEmulatorTester.TestCDecode`, `RISCVEmulatorTester32.TestCDecodeRV32`, `RISCVEmulatorTester.TestDecodeAndExcute`, `RISCVEmulatorTester.TestAMOSWAP`, `RISCVEmulatorTester.TestAMOADD`, `RISCVEmulatorTester.TestAMOXOR`, `RISCVEmulatorTester.TestAMOAND`, `RISCVEmulatorTester.TestAMOOR`, `RISCVEmulatorTester.TestAMOMIN`, `RISCVEmulatorTester.TestAMOMAX`, `RISCVEmulatorTester.TestAMOMINU`, `RISCVEmulatorTester.TestAMOMAXU`, `RISCVEmulatorTester.TestFloatInst`, `RISCVEmulatorTester.TestDoubleInst`, `RISCVEmulatorTester.TestFCVT`, `RISCVEmulatorTester.TestFDInverse`, `RISCVEmulatorTester.TestFloatLSInst`, `RISCVEmulatorTester.TestDoubleLSInst`, `RISCVEmulatorTester.TestFMV_X_WInst`

## Control Flow
The fixture owns fake GPR/FPR state and a small memory buffer. Tests encode or list instructions, decode them, execute them through callbacks, then assert PC, register, memory, and decoded pattern values. A 32-bit subclass covers RV32-specific compressed decode and register info.

The file has 825 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"gtest/gtest.h"`, `"lldb/Core/Address.h"`, `"lldb/Core/Disassembler.h"`, `"lldb/Core/PluginManager.h"`, `"lldb/Target/ExecutionContext.h"`, `"lldb/Utility/ArchSpec.h"`, `"lldb/Utility/RegisterValue.h"`, `"Plugins/Instruction/RISCV/EmulateInstructionRISCV.h"`, `"Plugins/Process/Utility/RegisterInfoPOSIX_riscv32.h"`, `"Plugins/Process/Utility/RegisterInfoPOSIX_riscv64.h"`, `"Plugins/Process/Utility/lldb-riscv-register-enums.h"`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
This is the main unit safety net for the RISCV instruction plugin used by LLDB stepping, expression evaluation side effects, and unwind support.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
The file mixes architectural semantics with hand-coded instruction words, so encoder mistakes can hide or create failures. Floating-point comparisons rely on exact bit patterns and APFloat conversions.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Built into `EmulatorTests`; failures generally mean RISCV decode tables, execute handlers, or register metadata changed.

Primary verification signal from this file: `RISCVEmulatorTester.testJAL`, `RISCVEmulatorTester.testJALR`, `RISCVEmulatorTester.test##name##Branched`, `RISCVEmulatorTester.test##name##Continued`, `RISCVEmulatorTester.TestAtomicSequence`, `RISCVEmulatorTester.TestCDecode`, `RISCVEmulatorTester32.TestCDecodeRV32`, `RISCVEmulatorTester.TestDecodeAndExcute`, `RISCVEmulatorTester.TestAMOSWAP`, `RISCVEmulatorTester.TestAMOADD`, `RISCVEmulatorTester.TestAMOXOR`, `RISCVEmulatorTester.TestAMOAND`, `RISCVEmulatorTester.TestAMOOR`, `RISCVEmulatorTester.TestAMOMIN`, `RISCVEmulatorTester.TestAMOMAX`, `RISCVEmulatorTester.TestAMOMINU`, `RISCVEmulatorTester.TestAMOMAXU`, `RISCVEmulatorTester.TestFloatInst`, `RISCVEmulatorTester.TestDoubleInst`, `RISCVEmulatorTester.TestFCVT`, `RISCVEmulatorTester.TestFDInverse`, `RISCVEmulatorTester.TestFloatLSInst`, `RISCVEmulatorTester.TestDoubleLSInst`, `RISCVEmulatorTester.TestFMV_X_WInst`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
