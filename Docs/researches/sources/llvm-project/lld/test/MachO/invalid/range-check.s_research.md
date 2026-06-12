# Research: sources/llvm-project/lld/test/MachO/invalid/range-check.s

## Purpose
This file is a Mach-O lld lit test for range checking for relocation addends and symbol references that exceed Mach-O encodings. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The important interface is lld diagnostic generation: malformed input or invalid command-line state must produce stable, checked error text. Representative symbols: `_main`, `_foo`, `_bar`, `_baz`, `__TEXT`, `_zero`. Representative sections or Mach-O names: `__TEXT`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`, `CHECK-DAG`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `not`, `FileCheck`. Lit feature constraints include `x86`. Embedded split-file fixtures include `bar.s`, `test.s`.

## Integration Points
This test integrates with the Mach-O driver, input-file readers, symbol resolver, and diagnostic printer. It protects user-facing error contracts that other tests may not see because they normally link valid inputs.

## Risks
Diagnostic tests are sensitive to wording, path normalization, and whether an error is reported before or after related validation.

## Test and Build Signals
The file contains 37 lines and 5 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`, `CHECK-DAG`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
