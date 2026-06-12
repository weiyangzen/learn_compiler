# Research: sources/llvm-project/lldb/source/Interpreter/Options.cpp

## Purpose
Implements LLDB command option infrastructure: option table construction, usage generation, option-set validation, completion, option-group aggregation, alias parsing, and normal parsing through LLDB's `OptionParser` wrapper.

## Important APIs and Data Structures
- `OptionParseError` wraps diagnostics with source locations for command-line parse errors.
- `Options` maintains required/optional option sets and seen options.
- `OptionGroupOptions` aggregates multiple `OptionGroup` definitions and delegates set/start/finish calls.
- Helpers reconstitute `Args` after getopt-style permutation and locate original argument indexes.

## Control Flow
Construction builds valid option sets from `OptionDefinition::usage_mask` and required flags. `GetLongOptions` lazily builds the getopt table and reports duplicate short options. `GenerateOptionUsage` renders compact usage lines and detailed help. `Parse` prepares `OptionParser`, loops over parsed options, validates platform-specific option validators, calls `SetOptionValue`, and returns remaining args in parser-permuted order. `ParseAlias` collects parsed options into an alias vector and removes them from the original input. Completion first parses option positions, then completes option names or delegates argument completion based on enum values and completion masks.

## Dependencies
Depends on `OptionParser`, diagnostics rendering, command interpreter/object/return infrastructure, target/platform access, ANSI formatting, `OptionDefinition`, LLVM errors, and `Args`.

## Integration Points
Every LLDB command with structured options uses this layer. It integrates command help, completion, aliases, platform validators, option groups, and command return diagnostics.

## Risks
The helper `FindArgumentIndexForOption` returns from inside the first loop iteration regardless of whether the first arg matched, which looks risky if that code path is reached with nonmatching leading args. Option parsing relies on global `OptionParser::Prepare` locking because getopt-style state is process-global. Duplicate short options are reported and disabled rather than hard-failing, which can hide command definition mistakes.

## Test/Build Signals
Strong signals include command option parser unit tests, completion tests for short/long/bare dash options, alias parsing tests preserving backtick quoting, usage text golden tests, validator tests with/without platform, and diagnostics source-location tests.
