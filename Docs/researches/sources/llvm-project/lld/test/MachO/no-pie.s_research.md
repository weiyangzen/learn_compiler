# Research: sources/llvm-project/lld/test/MachO/no-pie.s

## Purpose
This file is a Mach-O lld lit test for -no_pie behavior across x86_64, arm64, arm64e, and arm64_32 targets.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `_main`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`, `CHECK`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `not`, `FileCheck`. Lit feature constraints include `aarch64, x86`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 17 lines and 8 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`, `CHECK`. It only runs when lit features match `aarch64, x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
