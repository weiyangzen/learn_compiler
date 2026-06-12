# Research: sources/llvm-project/lld/test/MachO/load-hidden.s

## Purpose
This file is a Mach-O lld lit test for archive extraction semantics for hidden and regular object symbols under force-load variants. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `_foo`, `_bar`, `_baz`, `_test`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. Archive members are packed with `llvm-ar` to test lazy extraction and archive-search behavior. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `REGULAR-THEN-HIDDEN`, `HIDDEN-THEN-REGULAR`, `FORCE-THEN-HIDDEN`, `HIDDEN-THEN-FORCE`, `LAZY`, `TWICE`, `DUP`, `REQUIRES`, `RUN`, `CHECK-DAG`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `llvm-ar`, `llvm-nm`, `FileCheck`, `not`. Lit feature constraints include `x86`. Embedded split-file fixtures include `archive-foo.s`, `archive-baz.s`, `obj-bar.s`, `obj.s`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates.

## Test and Build Signals
The file contains 74 lines and 24 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REGULAR-THEN-HIDDEN`, `HIDDEN-THEN-REGULAR`, `FORCE-THEN-HIDDEN`, `HIDDEN-THEN-FORCE`, `LAZY`, `TWICE`, `DUP`, `REQUIRES`, `RUN`, `CHECK-DAG`, `REGULAR-THEN-HIDDEN-DAG`, `HIDDEN-THEN-REGULAR-DAG`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
