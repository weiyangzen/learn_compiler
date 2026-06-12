# Research: sources/llvm-project/lld/test/MachO/local-symbol-output.s

## Purpose
This file is a Mach-O lld lit test for selective preservation of local symbols using non-global symbol list options. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The checked APIs are Mach-O writer/linker options, load-command generation, symbol-table policy, dyld info, and output layout inspection tools. Representative symbols: `_foo`, `_bar`, `_baz`, `_main`, `_globby`, `__mh_execute_header`. Representative sections or Mach-O names: `__mh_execute_header`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `CONFLICT`, `REQUIRES`, `RUN`, `NO-LOCAL-NOT`, `NO-LOCAL`, `X-NO-STRIP-NOT`, `X-NO-STRIP-DAG`, `NO-STRIP-MULTI-NOT`, `NO-STRIP-MULTI-DAG`, `X-STRIP-NOT`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `not`, `FileCheck`, `llvm-nm`. Lit feature constraints include `x86`. Embedded split-file fixtures include `foo.txt`, `bar.txt`, `globby.txt`, `main.s`.

## Integration Points
This test ties Mach-O driver options to object writing and inspection. It serves as a regression point for ABI-visible output that spans parsing, layout, symbol policy, and metadata emission.

## Risks
The test checks ABI-visible Mach-O details, so unrelated writer or layout changes can require deliberate expectation updates. The large number of RUN lines means a single fixture change can affect several independent assertions in one file.

## Test and Build Signals
The file contains 144 lines and 43 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `CONFLICT`, `REQUIRES`, `RUN`, `NO-LOCAL-NOT`, `NO-LOCAL`, `X-NO-STRIP-NOT`, `X-NO-STRIP-DAG`, `NO-STRIP-MULTI-NOT`, `NO-STRIP-MULTI-DAG`, `X-STRIP-NOT`, `X-STRIP-DAG`, `STRIP-MULTI-NOT`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
