# Research: sources/llvm-project/compiler-rt/lib/sanitizer_common/tests/sanitizer_mac_test.cpp

## Purpose
This Apple-focused test verifies macOS and Darwin version parsing helpers in sanitizer common code.

## Important APIs/Data Structures
It references `ParseVersion`, `GetMacosAlignedVersion`, and `GetDarwinKernelVersion`. The tests use `u16` major/minor values and Darwin kernel version strings obtained through system APIs when available.

## Control Flow
Tests parse literal version strings, compare aligned macOS version outputs for current build modes, and query Darwin kernel version through sysctl-backed sanitizer helpers.

## Dependencies
The file is guarded by sanitizer platform macros and, on Apple, includes `sanitizer_mac.h`, `sys/sysctl.h`, Mach return codes, and GoogleTest.

## Integration Points
Version parsing controls sanitizer platform feature gating on Darwin targets, including compatibility behavior for macOS releases.

## Risks
The expected alignment behavior is platform- and SDK-dependent. Runtime system version APIs can behave differently across Apple OS variants.

## Test/Build Signals
Passing on Apple targets indicates Darwin version parsing and macOS-aligned version selection match sanitizer expectations.
