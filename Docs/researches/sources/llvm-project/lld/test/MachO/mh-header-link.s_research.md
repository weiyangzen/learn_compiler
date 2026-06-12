# Research: sources/llvm-project/lld/test/MachO/mh-header-link.s

## Purpose
This file is a Mach-O lld lit test for header-symbol references for dylib and executable outputs under dead stripping. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `__mh_dylib_header`, `__TEXT`, `__text`, `_main`, `__mh_execute_header`. Representative sections or Mach-O names: `__mh_dylib_header`, `__TEXT`, `__text`, `__mh_execute_header`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`, `DYLIB`, `DYLIB-NEXT`, `DYLIB-NEXT-EMPTY`, `ERR-DYLIB`, `ERR-EXEC`.

## Dependencies
Tool dependencies visible in the file include `not`, `split-file`, `llvm-mc`, `llvm-objdump`, `FileCheck`. Lit feature constraints include `x86`. Embedded split-file fixtures include `main.s`, `dylib.s`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 45 lines and 8 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`, `DYLIB`, `DYLIB-NEXT`, `DYLIB-NEXT-EMPTY`, `ERR-DYLIB`, `ERR-EXEC`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
