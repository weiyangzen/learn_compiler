# Research: sources/llvm-project/lldb/unittests/SymbolFile/DWARF/XcodeSDKModuleTests.cpp

## Purpose
This Apple-only test file validates parsing of Xcode SDK metadata from DWARF compile units. It covers `DW_AT_APPLE_sdk`, `DW_AT_LLVM_sysroot`, invalid SDK names, missing SDK attributes, public-vs-internal SDK selection, and mismatch reporting across multiple compile units.

## Important APIs/Data Structures
Important types include `PlatformMacOSX`, `XcodeSDK`, `DWARFCompileUnit`, `DWARFDIE`, `SymbolFileDWARF`, `YAMLModuleTester`, `SDKPathParsingTestData`, and the parameterized fixture `SDKPathParsingMultiparamTests`. The helper `createCompileUnits` emits YAML compile-unit entries for each SDK path under test.

## Control Flow
The tests construct YAML DWARF modules, retrieve the parsed module or compile unit, and call `ParseXcodeSDK`, `ResolveSDKPathFromDebugInfo`, or `GetSDKPathFromDebugInfo`. Parameterized cases append multiple compile units and assert whether the selected SDK path is internal, whether a mismatch was detected, and whether the resulting path contains the expected SDK substring.

## Dependencies
The file is compiled only under `__APPLE__`. It depends on Mac platform plugin initialization, host-info initialization through `SubsystemRAII`, DWARF YAML testing support, LLVM path utilities, gtest, and gmock.

## Integration Points
This coverage protects LLDB's macOS/iOS SDK resolution path used when debug information references SDKs. It integrates platform behavior with DWARF compile-unit metadata and affects module import, type-system setup, and SDK remapping.

## Risks
The tests are platform-gated, so non-Apple builds do not exercise this behavior. SDK path normalization is policy-heavy; changes in CommandLineTools handling or internal SDK preference can break expectations without parser failures.

## Test/Build Signals
Signals are gtest results on Apple hosts, including successful SDK type parsing, expected errors for invalid/missing attributes, and parameterized mismatch/internal/public path outcomes.
