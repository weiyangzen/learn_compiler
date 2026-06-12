# Research: sources/llvm-project/bolt/test/X86/lit.local.cfg

## Purpose

`sources/llvm-project/bolt/test/X86/lit.local.cfg` configures the X86 BOLT lit subdirectory by constraining local execution to x86 targets and excluding tests when the target support is unavailable. It is a lit configuration with 7 source line(s).

## Important APIs/Data Structures

- `config.root.targets` and `llvm_config.feature_config` are the lit configuration APIs used to detect target support.
- `config.unsupported = True` is the main control flag when x86 is unavailable.
- The file has no assembly data structures; its relevant state is lit feature availability.

## Control Flow

Lit evaluates the local target list, checks whether `X86` is enabled, and marks the whole directory unsupported when the target is absent. No binary is built by this file.

## Dependencies

Depends on LLVM lit configuration objects made available by the parent BOLT test suite.

## Integration Points

Integrates with the parent lit suite by gating every test in this directory on X86 target availability.

## Risks

The risk is over-gating or under-gating the directory: a wrong feature check either hides valid tests or runs x86-only tests on unsupported builds.

## Test/Build Signals

The build signal is lit discovery: with X86 in `config.root.targets`, tests remain enabled; without it, the directory is marked unsupported.
