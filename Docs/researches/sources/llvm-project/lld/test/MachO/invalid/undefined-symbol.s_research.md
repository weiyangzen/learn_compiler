# Research: sources/llvm-project/lld/test/MachO/invalid/undefined-symbol.s

## Purpose
This file is a Mach-O lld lit test for undefined-symbol diagnostics across direct objects, archives, weak handling, and demangling. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The important interface is lld diagnostic generation: malformed input or invalid command-line state must produce stable, checked error text. Representative symbols: `__ZN3foo3barEi`, `_main`, `_bar`, `_anotherref`. Representative sections or Mach-O names: `__ZN3foo3barEi`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. Archive members are packed with `llvm-ar` to test lazy extraction and archive-search behavior. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. FileCheck prefixes drive separate assertions: `REQUIRES`, `RUN`, `CHECK`, `CHECK-NEXT`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `llvm-ar`, `not`, `FileCheck`. Lit feature constraints include `x86`. Embedded split-file fixtures include `foo.s`, `main.s`.

## Integration Points
This test integrates with the Mach-O driver, input-file readers, symbol resolver, and diagnostic printer. It protects user-facing error contracts that other tests may not see because they normally link valid inputs.

## Risks
Diagnostic tests are sensitive to wording, path normalization, and whether an error is reported before or after related validation.

## Test and Build Signals
The file contains 42 lines and 16 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `REQUIRES`, `RUN`, `CHECK`, `CHECK-NEXT`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
