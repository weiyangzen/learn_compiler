# Research: sources/llvm-project/lldb/source/Utility/XcodeSDK.cpp

## Purpose
Implements parsing, canonicalization, comparison, merging, module-support checks, target-triple mapping, and Xcode contents-path discovery for SDK names.

## Important APIs/Data Structures
`XcodeSDK` stores `m_name` and `m_sysroot`. Important APIs include the `Info` constructor, assignment/equality, `Parse`, `IsAppleInternalSDK`, `GetVersion`, `GetType`, `GetString`, `GetSysroot`, `Merge`, `GetCanonicalName`, `SDKSupportsModules`, `GetSDKTypeForTriple`, and `FindXcodeContentsDirectoryInPath`. `Info` supports ordering/equality.

## Control Flow
SDK names are parsed by consuming known prefixes, then a version with at least major/minor dot structure, then optional internal markers. Merge chooses the greater parsed `Info`, with internal SDK status winning when versions otherwise do not. Triple mapping switches on LLVM OS and environment.

## Dependencies
Uses `FileSpec`, LLDB types, LLVM `Triple`, `VersionTuple`, and path utilities.

## Integration Points
Platform, target, module import, and sysroot selection logic can use this file to reason about Apple and Linux SDKs.

## Risks
Adding a new SDK type requires updating prefix parsing, naming, canonical names, module support, and triple mapping. Version parsing ignores names without the expected dotted form. `Merge` mutates sysroot filename to follow changed SDK name.

## Test/Build Signals
Tests should cover every SDK type, internal marker variants, canonical names, merge ordering, sysroot filename update, module support thresholds, triple-to-SDK mapping including simulators/MacABI, and `.app/Contents` path discovery.
