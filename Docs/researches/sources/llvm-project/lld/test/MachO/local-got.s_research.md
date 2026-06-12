# Research: sources/llvm-project/lld/test/MachO/local-got.s

## Purpose
This file is a Mach-O lld lit test for GOT generation for locally bound symbols in PIE and non-PIE Mach-O outputs.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `__TEXT`, `__cstring`, `__DATA_CONST`, `__got`, `_hello_its_me`, `_main`, `_hello_world`, `_goodbye_world`. Representative sections or Mach-O names: `__TEXT`, `__cstring`, `__DATA_CONST`, `__got`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `CHECK,PIE`, `CHECK,NO-PIE`, `REQUIRES`, `RUN`, `CHECK`, `CHECK-NEXT`, `NO-PIE`, `NO-PIE-NEXT`, `PIE`, `PIE-NEXT`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `llvm-objdump`, `FileCheck`. Lit feature constraints include `x86`. The test also depends on adjacent `Inputs` fixtures from the Mach-O test directory.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 74 lines and 10 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `CHECK,PIE`, `CHECK,NO-PIE`, `REQUIRES`, `RUN`, `CHECK`, `CHECK-NEXT`, `NO-PIE`, `NO-PIE-NEXT`, `PIE`, `PIE-NEXT`, `CHECK-EMPTY`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
