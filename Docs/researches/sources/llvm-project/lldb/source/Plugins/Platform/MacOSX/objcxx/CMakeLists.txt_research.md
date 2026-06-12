# Research: sources/llvm-project/lldb/source/Plugins/Platform/MacOSX/objcxx/CMakeLists.txt

## Purpose
Builds the Objective-C++ CoreSimulator support library used by Apple simulator platforms.

## Important APIs/data structures
Defines `lldbPluginPlatformMacOSXObjCXX` from `PlatformiOSSimulatorCoreSimulatorSupport.mm` and links against CoreFoundation and Foundation on Darwin.

## Control flow
CMake declares one LLDB library target, sets its source file, links LLDB support libraries, and adds framework dependencies when building on Darwin.

## Dependencies
Depends on LLDB build macros, Objective-C++ compilation, `lldbHost`, `lldbUtility`, and Apple CoreFoundation/Foundation frameworks.

## Integration points
Provides the compiled implementation for `PlatformiOSSimulatorCoreSimulatorSupport.h` consumers elsewhere in the MacOSX platform plugin family.

## Risks
The target is platform-sensitive because the `.mm` implementation requires Apple frameworks and Objective-C runtime selectors. Non-Darwin builds must avoid framework linkage.

## Test/build signals
Build validation should ensure Objective-C++ compilation is enabled and framework linkage succeeds on Darwin while non-Darwin configuration remains clean.
