# Research: sources/llvm-project/lldb/packages/Python/lldbsuite/test/cpu_feature.py

## Purpose
`cpu_feature.py` provides platform-agnostic CPU feature probes for LLDB tests that require architecture features such as MTE, pointer authentication, SVE, SME, LASX, or LSX.

## Important APIs/Data Structures
`CPUFeature` stores a Linux `/proc/cpuinfo` flag and/or Darwin `sysctl` key. It implements `__str__`, `is_supported`, `_is_supported_linux`, and `_is_supported_darwin`. `AArch64` and `Loong` group predefined feature constants, and `ALL_ARCHS` enables reverse lookup for display names.

## Control Flow
`is_supported` chooses Linux or Darwin probing based on the triple regex. Linux probing runs `cat /proc/cpuinfo`, extracts the first `Features:` line, and checks membership. Darwin probing runs `sysctl -n <key>` and expects output `1`.

## Dependencies
It imports `re` and relies on a caller-provided `cmd_runner` returning `(err, retcode, output)` with `err.Fail()`.

## Integration Points
`decorators.skipUnlessFeature` uses `CPUFeature` with a test case's `isSupported` method. Tests can refer to grouped constants such as `AArch64.MTE`.

## Risks
The Linux parser assumes a `Features:` line and homogeneous processor features. The triple regex only recognizes broad Linux and Apple shapes. Missing feature metadata returns false with a printed diagnostic.

## Test/Build Signals
Signals are skip decisions for feature-gated tests and diagnostic messages beginning `CPU feature check failed:`. Incorrect probes either skip supported tests or run tests on unsupported hardware.
