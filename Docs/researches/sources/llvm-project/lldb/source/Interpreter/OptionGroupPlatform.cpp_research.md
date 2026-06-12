# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupPlatform.cpp

## Purpose
This file implements platform selection and platform attribute options for commands that create or match LLDB platforms.

## Important APIs/Data Structures
Important APIs include `CreatePlatformWithOptions`, `OptionParsingStarting`, `GetDefinitions`, `SetOptionValue`, and `PlatformMatches`. State includes `m_platform_name`, `m_os_version`, `m_sdk_sysroot`, `m_sdk_build`, and `m_include_platform_option`.

## Control Flow
Parsing resets all state, then accepts platform name, version, build, and sysroot. `GetDefinitions` conditionally drops the platform-name option when callers only want version/build/sysroot attributes. `CreatePlatformWithOptions` creates a named platform or resolves one from architecture, validates architecture compatibility, optionally selects it, and applies SDK/OS settings. `PlatformMatches` compares existing platforms against parsed filters.

## Dependencies
The implementation depends on `CommandInterpreter`, `Debugger`, `PlatformList`, `Platform`, `ArchSpec`, `OptionParser`, `llvm::VersionTuple`, and `Status`.

## Integration Points
Target and platform commands use this group alongside architecture options. It bridges command-line options with the debugger's selected platform list and platform plugin factory.

## Risks
When `m_include_platform_option` is false, option indices are shifted before lookup; mismatches between definitions and parsing can mis-handle options. Platform creation can fail because of missing plugins or architecture incompatibility. Version parsing errors are reported at option parse time.

## Test/Build Signals
Tests should cover named platform creation, architecture-derived platform creation, selected-platform updates, version parse errors, sysroot/build propagation, and `PlatformMatches`. Build signals include linkage to platform plugin/list APIs.
