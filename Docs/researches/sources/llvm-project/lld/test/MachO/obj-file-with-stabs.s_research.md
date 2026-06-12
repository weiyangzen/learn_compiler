# Research: sources/llvm-project/lld/test/MachO/obj-file-with-stabs.s

## Purpose
This file is a Mach-O lld lit test for linking an object that contains STABS/debug-style symbol entries. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `__text`, `__TEXT`, `__compact_unwind`, `__LD`, `_main`. Representative sections or Mach-O names: `__text`, `__TEXT`, `__compact_unwind`, `__LD`.

## Control Flow
The file is consumed by lit as local test configuration or as a direct fixture for adjacent Mach-O tests. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `yaml2obj`. Lit feature constraints include `x86`. Embedded split-file fixtures include `!mach-o`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 141 lines and 2 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
