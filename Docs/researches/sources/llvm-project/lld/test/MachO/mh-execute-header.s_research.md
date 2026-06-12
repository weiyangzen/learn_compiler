# Research: sources/llvm-project/lld/test/MachO/mh-execute-header.s

## Purpose
This file is a Mach-O lld lit test for the synthesized __mh_execute_header symbol in PIE and non-PIE executables.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `__TEXT`, `__text`, `__mh_execute_header`, `_main`. Representative sections or Mach-O names: `__TEXT`, `__text`, `__mh_execute_header`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `PIE`, `NO-PIE`, `REQUIRES`, `RUN`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `llvm-objdump`, `FileCheck`. Lit feature constraints include `x86`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 16 lines and 6 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `PIE`, `NO-PIE`, `REQUIRES`, `RUN`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
