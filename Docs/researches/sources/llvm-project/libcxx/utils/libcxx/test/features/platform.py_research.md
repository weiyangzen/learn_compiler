# Research: sources/llvm-project/libcxx/utils/libcxx/test/features/platform.py

## Purpose
This module detects target and build-host platform features for libc++ lit tests.

## Important APIs and Data Structures
It exports `features`. `_getAndroidDeviceApi(cfg)` builds and runs a program using `<android/api-level.h>` to produce `android-device-api=<level>`. Other features identify Darwin, Windows, Windows DLL linkage, Linux, Android, NetBSD, FreeBSD, Picolibc, AMDGPU, NVPTX, LLVM libc, and build-host platforms.

## Control Flow
Target platform features evaluate compiler macros or build/run probes. `windows-dll` first checks that an iostream program builds, then runs a Windows program that determines whether `std::cout` comes from a DLL rather than the executable image; it adds `-DTEST_WINDOWS_DLL` on success. Build-host features use `sys.platform` and `platform.system()`.

## Dependencies
It imports DSL helpers `programOutput`, `Feature`, `compilerMacros`, `programSucceeds`, `AddCompileFlag`, and `sourceBuilds`, plus Python `platform` and `sys`.

## Integration Points
Tests use these features for platform-specific guards and expected failures. Availability features also depend on target and stdlib features already present in `available_features`.

## Risks
Macro-based detection reflects the target compiler configuration, while build-host features reflect the Python host. Cross-compilation can make run-based features unavailable or expensive. The Windows DLL probe is specific to PE image layout and data-symbol behavior.

## Test/Build Signals
Lit feature output should include the target OS feature and build-host feature appropriate to the run. Android runs should include a concrete device API feature when target execution works.
