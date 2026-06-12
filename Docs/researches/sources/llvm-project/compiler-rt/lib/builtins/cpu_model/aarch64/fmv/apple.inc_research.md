# Research: sources/llvm-project/compiler-rt/lib/builtins/cpu_model/aarch64/fmv/apple.inc

## Purpose
Implements Apple-specific AArch64 FMV feature detection using sysctl and Apple CPU capability interfaces.

## Important APIs/Data Structures
Uses `sysctl` keys and optional `arm/cpu_capabilities_public.h` bits to set entries in `__aarch64_cpu_features.features`. It defines helper macros such as `CHECK_BIT` and capability bit constants for SME-related features.

## Control Flow
The initializer queries Apple platform capabilities, checks individual feature indicators, and sets matching FMV bits. Conditional compilation handles SDKs with or without public CPU capability headers.

## Dependencies
Depends on `TargetConditionals.h`, `sys/sysctl.h`, and optional Apple ARM capability headers, all reached through this listed include fragment.

## Integration Points
Included by `aarch64.c` on `__APPLE__` targets for function multiversioning dispatch.

## Risks
Apple SDK availability and OS-version differences can hide declarations. Incorrect sysctl names or capability masks would change dispatch behavior only on Apple targets.

## Test/Build Signals
Build across supported Apple SDK versions. Runtime tests should compare selected FMV bits on known Apple Silicon hardware and under older SDK header configurations.
