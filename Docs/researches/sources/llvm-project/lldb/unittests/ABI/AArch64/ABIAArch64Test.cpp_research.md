# Research: sources/llvm-project/lldb/unittests/ABI/AArch64/ABIAArch64Test.cpp

## Purpose
Tests AArch64 ABI plugins' ability to augment register metadata with DWARF and EH-frame numbers.

## Important APIs/data structures
Defines `ABIAArch64TestFixture` parameterized by target triple strings. Uses `ABI::FindPlugin`, `ABISysV_arm64`, `ABIMacOSX_arm64`, `DynamicRegisterInfo::Register`, and ARM64 register-number utility namespaces.

## Control flow
Fixture setup initializes AArch64 target info/MC and both ABI plugins. The test creates a single `pc` register, calls `AugmentRegisterInfo`, and verifies the register remains present with expected EH-frame and DWARF numbers. The suite runs for Linux AArch64 and Apple arm64 triples.

## Dependencies
Depends on AArch64 LLVM target initialization, LLDB ABI plugins, dynamic register info, `ArchSpec`, and gtest.

## Integration points
Integrates ABI plugin behavior with dynamic register discovery, ensuring generic register records receive architecture-specific numbering used by unwinding and debug info.

## Risks
The test only covers `pc`; regressions in other registers or register sets may not be detected. Global plugin initialization/termination must stay balanced.

## Test/build signals
Build requires the AArch64 LLVM target and `lldbPluginABIAArch64`. Test success is gtest pass for both parameterized triples.
