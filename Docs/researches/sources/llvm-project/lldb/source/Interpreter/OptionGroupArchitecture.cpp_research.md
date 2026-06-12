# Research: sources/llvm-project/lldb/source/Interpreter/OptionGroupArchitecture.cpp

## Purpose
This file implements a reusable option group for an architecture selector, exposed as `--arch`/`-a`.

## Important APIs/Data Structures
`OptionGroupArchitecture::GetDefinitions` returns a single `OptionDefinition`. `SetOptionValue` stores the architecture string in `m_arch_str`. `GetArchitecture` resolves that string through `Platform::GetAugmentedArchSpec`.

## Control Flow
Option parsing starts by clearing `m_arch_str`. When `-a` is parsed, the raw argument is stored. Later callers request an `ArchSpec`; resolution uses the platform to augment or normalize the architecture string and returns whether the result is valid.

## Dependencies
The implementation depends on `OptionGroupArchitecture.h`, `OptionParser`, `Platform`, and `ArchSpec`.

## Integration Points
Target creation, platform creation, and commands that need an architecture override can compose this option group with other `OptionGroupOptions`. It is commonly paired with platform options.

## Risks
The group does not validate at parse time; invalid architecture strings are only detected when `GetArchitecture` is called. Callers that forget to call it may silently ignore invalid input.

## Test/Build Signals
Tests should parse `--arch` and verify valid/invalid `ArchSpec` resolution for host and platform-specific architecture aliases. Build signals are straightforward compile/link checks against `Platform::GetAugmentedArchSpec`.
