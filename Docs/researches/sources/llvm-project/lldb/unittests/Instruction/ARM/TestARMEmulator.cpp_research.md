# Research: sources/llvm-project/lldb/unittests/Instruction/ARM/TestARMEmulator.cpp

## Purpose
Tests a focused ARM instruction-emulation case, ensuring a store-register-with-translation instruction computes the expected offset and memory access context.

## Important APIs and Data Structures
`EmulateInstructionARM`, `ARMEmulatorTester`, `RegisterValue`, ARM DWARF register numbers, `ArchSpec`, and memory/register callback hooks.

Parsed source signals:
- Includes: `"gtest/gtest.h"`, `"Plugins/Instruction/ARM/EmulateInstructionARM.h"`, `"Utility/ARM_DWARF_Registers.h"`, `"lldb/Core/Address.h"`, `"lldb/Core/PluginManager.h"`, `"lldb/Utility/ArchSpec.h"`, `"lldb/Utility/RegisterValue.h"`, `<map>`
- Local classes/structs: `ARMEmulatorTester`, `TestARMEmulator`
- Local test-generation macros: No local preprocessor test macros.
- Test cases or build targets: `TestARMEmulator.TestSTRT1AddsOffset`

## Control Flow
The tester subclass provides fake register and memory callbacks, initializes architecture state, decodes an ARM instruction, executes it, and checks resulting memory/register observations.

The file has 136 lines. Its control surface is intentionally narrow: setup code creates the required LLDB subsystem state or fixtures, the test/build declarations exercise one behavior group, and assertions or CMake target declarations make the expected contract explicit.

## Dependencies
Direct dependencies visible from the file are: `"gtest/gtest.h"`, `"Plugins/Instruction/ARM/EmulateInstructionARM.h"`, `"Utility/ARM_DWARF_Registers.h"`, `"lldb/Core/Address.h"`, `"lldb/Core/PluginManager.h"`, `"lldb/Utility/ArchSpec.h"`, `"lldb/Utility/RegisterValue.h"`, `<map>`

Build-level dependencies visible from this file are: No CMake targets declared in this source file.

## Integration Points
Covers LLDB's ARM instruction plugin used for stepping, prologue analysis, and memory side-effect emulation.

The integration boundary is the public or plugin-internal LLDB API named above, not unrelated project code. This report intentionally stays within the listed source file and its directly included/tested contracts.

## Risks
Instruction encodings, register-number mappings, and callback contexts must stay synchronized with the ARM plugin.

When changing nearby implementation code, preserve the observable contracts asserted here before broadening the tests. Platform gates and fixture staging are part of the contract where present.

## Test/Build Signals
Part of `EmulatorTests`; failures indicate ARM emulator decode/execute behavior changed.

Primary verification signal from this file: `TestARMEmulator.TestSTRT1AddsOffset`. In the LLDB tree these tests are normally exercised through the corresponding `add_lldb_unittest` target rather than by compiling the file standalone.
