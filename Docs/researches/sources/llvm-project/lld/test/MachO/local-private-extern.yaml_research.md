# Research: sources/llvm-project/lld/test/MachO/local-private-extern.yaml

## Purpose
This file is a Mach-O lld lit test for preserving private-extern/local symbol treatment from YAML-created Mach-O input. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
YAML-described Mach-O records are materialized with `yaml2obj`, so the important structures are load commands, symbol tables, segments, sections, and encoded dyld metadata. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `_foo`, `_bar`, `__DATA`, `__data`. Representative sections or Mach-O names: `__DATA`, `__data`.

## Control Flow
One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `RUN`, `CHECK`.

## Dependencies
Tool dependencies visible in the file include `not`, `yaml2obj`, `llvm-nm`, `FileCheck`. Embedded split-file fixtures include `!mach-o`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 81 lines and 4 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `RUN`, `CHECK`. Build signals come from `yaml2obj` fixture materialization and Mach-O linker/object-tool behavior.
