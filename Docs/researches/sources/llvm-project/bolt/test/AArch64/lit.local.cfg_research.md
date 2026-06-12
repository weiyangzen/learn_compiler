# Research: sources/llvm-project/bolt/test/AArch64/lit.local.cfg

## Purpose

`lit.local.cfg` provides local lit configuration for the AArch64 BOLT test directory. In this file, the main behavior is marking the directory unsupported unless the configured target list contains AArch64.

## Important APIs/Data Structures

The file uses lit's Python configuration objects, mainly `config.root.targets` and `config.unsupported`. It does not define production APIs; its data structure is the test-suite configuration state that lit evaluates before scheduling tests.

## Control Flow

When lit discovers the directory, it executes this Python snippet. The script checks whether `AArch64` is present in `config.root.targets`; if not, it sets `config.unsupported = True`. That stops all tests in this directory from running on builds that lack the AArch64 backend.

## Dependencies

The file depends on lit's configuration execution environment and on the root test configuration populating `targets` with LLVM target names. It also depends on the spelling `AArch64` matching the backend target name used by LLVM's build configuration.

## Integration Points

This file gates the assembly, C/C++, YAML, and object-file tests in `bolt/test/AArch64`. It integrates with lit test discovery rather than with BOLT runtime code directly, ensuring unsupported build bots skip the directory cleanly.

## Risks

If the root configuration changes the shape or spelling of `targets`, this gate could incorrectly skip valid tests or run AArch64 tests against a build without the required backend. Because it gates the whole directory, a mistake has broad coverage impact.

## Test/Build Signals

Build/test signals are visible in lit scheduling: AArch64-enabled builds should discover and run this directory, while builds without the target should report it unsupported rather than producing assembler or BOLT target errors.
