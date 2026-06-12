# Research: sources/llvm-project/compiler-rt/test/xray/TestCases/Posix/quiet-start.cpp

## Purpose
Checks XRay runtime startup diagnostics for noisy, quiet, and default verbosity.

## Important APIs/Data Structures
Uses a simple `main` linked against `%xraylib`; behavior comes from runtime startup configuration.

## Control Flow
Lit runs the same binary with `verbosity=1`, `verbosity=0`, and empty options, checking corresponding output prefixes.

## Dependencies
Depends on compiler-rt XRay runtime headers, clang XRay instrumentation flags, lit substitutions, FileCheck, and POSIX or C++ runtime facilities named in the source.

## Integration Points
Integrates clang-emitted XRay sleds, compiler-rt runtime mode/patching behavior, and lit/FileCheck validation for POSIX targets.

## Risks
Runtime diagnostic text is user-visible and therefore brittle if messages change.

## Test/Build Signals
RUN links with `%xraylib` and uses FileCheck prefixes `NOISY`, `QUIET`, and `DEFAULT`.
