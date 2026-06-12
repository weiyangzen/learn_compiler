# Research: sources/llvm-project/lld/test/MachO/invalid/reserved-section-name.s

## Purpose
This file is a Mach-O lld lit test for diagnosing user input that defines linker-reserved sections such as __DATA_CONST,__got.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The important interface is lld diagnostic generation: malformed input or invalid command-line state must produce stable, checked error text. Representative symbols: `__DATA_CONST`, `__got`, `_main`, `_foo`. Representative sections or Mach-O names: `__DATA_CONST`, `__got`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. Negative invocations are wrapped in `not` and pipe stderr to `FileCheck` so the expected failure mode is part of the contract. FileCheck prefixes drive separate assertions: `XFAIL`, `REQUIRES`, `RUN`, `CHECK`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `not`, `FileCheck`. Lit feature constraints include `main-run-twice`, `x86`.

## Integration Points
This test integrates with the Mach-O driver, input-file readers, symbol resolver, and diagnostic printer. It protects user-facing error contracts that other tests may not see because they normally link valid inputs.

## Risks
Diagnostic tests are sensitive to wording, path normalization, and whether an error is reported before or after related validation.

## Test and Build Signals
The file contains 23 lines and 2 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `XFAIL`, `REQUIRES`, `RUN`, `CHECK`. It only runs when lit features match `main-run-twice`, `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
