# Research: sources/llvm-project/lld/test/MachO/local-alias-to-weak.s

## Purpose
This file is a Mach-O lld lit test for coalescing between local aliases and weak definitions, including dead-strip effects. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `__objc_protolist`, `__DATA`, `__data`, `_alias`, `_ref`, `_weak`, `_zeros`, `_main`, `_foo`, `_bar`. Representative sections or Mach-O names: `__objc_protolist`, `__DATA`, `__data`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `NO-DEAD-STRIP`, `REQUIRES`, `RUN`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `SUB-NOSUB`, `SUB-NOSUB-NEXT`, `SUB-NOSUB-EMPTY`, `NOSUB-SUB`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `llvm-objdump`, `FileCheck`, `not`. Lit feature constraints include `x86`. Embedded split-file fixtures include `weak-then-local.s`, `local-then-weak.s`, `no-subsections.s`, `no-dead-strip.s`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 149 lines and 16 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `NO-DEAD-STRIP`, `REQUIRES`, `RUN`, `CHECK`, `CHECK-NEXT`, `CHECK-EMPTY`, `SUB-NOSUB`, `SUB-NOSUB-NEXT`, `SUB-NOSUB-EMPTY`, `NOSUB-SUB`, `NOSUB-SUB-NEXT`, `NOSUB-SUB-EMPTY`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
