# Research: sources/llvm-project/lldb/unittests/Platform/PlatformMacOSXTest.cpp

## Purpose
This file tests macOS platform architecture reporting and device-support directory name parsing on Apple hosts.

## Important APIs and Data Structures
Key APIs are `PlatformMacOSX::GetSupportedArchitectures` and `PlatformMacOSX::ParseVersionBuildDir`. The helper `containsArch` compares `ArchSpec` values with `IsExactMatch`. `NameAndResult` holds directory name, expected `VersionTuple`, and expected build string.

## Control Flow
The fixture initializes file-system, host-info, and macOS platform subsystems. Under `__APPLE__`, tests create a `PlatformMacOSX`, check x86_64 support, optionally check arm hosts expose arm64 iOS support, and iterate sample device-support directory names through the parser.

## Dependencies
Dependencies include the MacOSX platform plugin, host architecture APIs, LLVM `VersionTuple`, and GoogleTest.

## Integration Points
The file protects macOS platform integration with architecture selection and SDK/device-support directory discovery logic.

## Risks
Most assertions are compiled only on Apple. Directory naming formats evolve, so parser coverage needs updates when Apple introduces new variants.

## Test/Build Signals
Passing on Apple signals expected architecture support and correct parsing of examples such as `17.0 (23A200) arm64e` and hardware-prefixed device-support directories.
