# Research: sources/llvm-project/lldb/unittests/Utility/XcodeSDKTest.cpp

## Purpose
Tests XcodeSDK parsing, merging, module-support decisions, canonical names, target triple mapping, and Xcode Contents path discovery.

## Important APIs/Data Structures
XcodeSDK, XcodeSDK::Info, GetType, GetVersion, IsAppleInternalSDK, GetSysroot, Merge, GetString, SDKSupportsModules, GetCanonicalName, GetSDKTypeForTriple, FindXcodeContentsDirectoryInPath, FileSpec, llvm::Triple, VersionTuple.

## Control Flow
Tests parse SDK names and versions, merge type/version/internal/sysroot data, check module support per SDK/version, round-trip Info through canonical names and constructors, map triples to SDK types, and scan sample paths for .app/Contents components.

## Dependencies
Depends on lldb/Utility/XcodeSDK.h, FileSpec, llvm/TargetParser/Triple.h, llvm StringRef/VersionTuple, and gtest.

## Integration Points
XcodeSDK drives Apple platform SDK selection and sysroot handling for targets, expression parsing, and module support decisions.

## Risks
Apple platform naming evolves; this file currently encodes XR/XROS, bridgeOS, watchOS, tvOS, iOS, macOS, and Linux cases. Case-sensitive Contents path matching is intentional.

## Test/Build Signals
Utility gtests provide broad exact-value coverage for SDK name parsing and triple mapping.
