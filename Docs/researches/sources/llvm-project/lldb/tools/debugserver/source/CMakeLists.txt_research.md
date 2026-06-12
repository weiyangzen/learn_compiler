# Research: sources/llvm-project/lldb/tools/debugserver/source/CMakeLists.txt

## Purpose
Builds the debugserver common library and executables, including code signing, entitlements, Mach Interface Generator output, platform framework links, and embedded-platform variants.

## Important APIs and Data Structures
- `check_certificate` and `get_debugserver_codesign_identity`: locate explicit, development, LLVM, or ad-hoc signing identities.
- `LLDB_ENABLE_ARM64E_DEBUGSERVER`: option controlling arm64e debugserver slices on capable macOS hosts.
- `generated_mach_interfaces`: MIG outputs from `MacOSX/dbgnub-mig.defs`.
- `lldbDebugserverCommonSources`: central source list for the shared debugserver implementation library.
- Targets `lldbDebugserverCommon`, `debugserver`, and optional `debugserver-nonui`.

## Control Flow
CMake configures include paths, signing identity selection, linker flags that embed the info plist, warning suppressions, arm64e capability/default detection, Apple/private framework discovery, entitlement selection, OS log definition, MIG sysroot discovery, optional energy support, and MIG generation. It configures a version source, builds the common library, links platform libraries, creates the `debugserver` tool with entitlements, adds Xcode framework-copy signing workaround, and on embedded Apple platforms creates compile definitions and a non-UI variant.

## Dependencies
Depends on CMake compiler/library checks, Apple tools (`security`, `xcrun`, `mig`, `sysctl`), Darwin SDKs/private frameworks, LLDB CMake macros, entitlements/resource plists, and many debugserver source files.

## Integration Points
Included by `tools/debugserver/CMakeLists.txt`. Its outputs support LLDB's Darwin remote debugging path and are consumed by tests that require debugserver.

## Risks
Code signing identity and entitlement selection are fragile and directly affect test/runtime attach permissions. MIG silently requires a valid SDK root, so the script hard-fails when it cannot find one. Private framework availability gates embedded builds and may set `SKIP_TEST_DEBUGSERVER`.

## Test and Build Signals
Configuration messages indicate arm64e and energy support decisions. Successful builds generate `mach_exc*` files, `lldbDebugserverCommon`, and `debugserver`; signing failures or missing entitlements typically appear at build or test execution time.
