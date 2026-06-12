# Research: sources/llvm-project/lld/test/MachO/invalid/stub-link.s

## Purpose
This file is a Mach-O lld lit test for failure reporting when a TAPI stub exposes an unusable or non-reexported symbol reference.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The important interface is lld diagnostic generation: malformed input or invalid command-line state must produce stable, checked error text. Representative symbols: `__cache_handle_memory_pressure_event`, `_from_non_reexported_tapi_dylib`, `__TEXT`, `__text`, `_main`. Representative sections or Mach-O names: `__cache_handle_memory_pressure_event`, `__TEXT`, `__text`.

## Control Flow
Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. FileCheck prefixes drive separate assertions: `UNSUPPORTED`, `REQUIRES`, `RUN`, `CHECK-DAG`.

## Dependencies
Tool dependencies visible in the file include `llvm-mc`, `not`, `FileCheck`. Lit feature constraints include `target={{.*}}-darwin{{.*}}`, `target=x86{{.*}}`.

## Integration Points
This test integrates with the Mach-O driver, input-file readers, symbol resolver, and diagnostic printer. It protects user-facing error contracts that other tests may not see because they normally link valid inputs.

## Risks
Diagnostic tests are sensitive to wording, path normalization, and whether an error is reported before or after related validation.

## Test and Build Signals
The file contains 21 lines and 4 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `UNSUPPORTED`, `REQUIRES`, `RUN`, `CHECK-DAG`. It only runs when lit features match `target={{.*}}-darwin{{.*}}`, `target=x86{{.*}}`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
