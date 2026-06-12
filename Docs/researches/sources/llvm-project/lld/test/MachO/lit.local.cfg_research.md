# Research: sources/llvm-project/lld/test/MachO/lit.local.cfg

## Purpose
This file is the local lit configuration for the Mach-O lld test directory. It derives target availability features used to include or skip platform-specific tests.

## Important APIs and Data Structures
The file configures lit substitutions and feature flags for this directory, using Python conditionals over the test configuration object. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools.

## Control Flow
The file is consumed by lit as local test configuration or as a direct fixture for adjacent Mach-O tests. FileCheck prefixes drive separate assertions: `FIXME`.

## Dependencies
Tool dependencies visible in the file include `not`.

## Integration Points
The configuration is loaded by lit before tests in this directory run, so it indirectly controls which Mach-O tests are enabled and what target features they can rely on.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 36 lines and 0 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `FIXME`. There is no RUN line; the signal is whether lit can import the file and derive features without breaking directory discovery.
