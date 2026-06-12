# Research: sources/llvm-project/lld/test/MachO/load-commands.s

## Purpose
This file is a Mach-O lld lit test for baseline load-command contents for executable, dylib, and bundle outputs.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `_main`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `COMMON`, `EXEC`, `NEXEC`, `DYLIB`, `NDYLIB`, `BUNDLE`, `NBUNDLE`, `REQUIRES`, `RUN`, `COMMON-DAG`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `llvm-objdump`, `FileCheck`, `not`. Lit feature constraints include `x86`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 55 lines and 17 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `COMMON`, `EXEC`, `NEXEC`, `DYLIB`, `NDYLIB`, `BUNDLE`, `NBUNDLE`, `REQUIRES`, `RUN`, `COMMON-DAG`, `EXEC-NEXT`, `EXEC-DAG`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
