# Research: sources/llvm-project/lld/test/MachO/map-file.s

## Purpose
This file is a Mach-O lld lit test for Mach-O map-file contents for regular objects, literals, ICF, and stripped symbols. It carries embedded fixtures so the scenario is reproducible without reaching outside the listed test body.

## Important APIs and Data Structures
Assembly input defines Mach-O sections, symbols, relocations, and directives that are assembled with `llvm-mc` before lld is invoked. The main data structure is lld's map-file stream, which attributes output addresses and sizes back to archive members, object files, sections, and symbols. Representative symbols: `_hello_world`, `__text`, `__stubs`, `__stub_helper`, `__cstring`, `__unwind_info`, `__eh_frame`, `__got`, `__la_symbol_ptr`, `__data`. Representative sections or Mach-O names: `__text`, `__stubs`, `__stub_helper`, `__cstring`, `__unwind_info`, `__eh_frame`, `__got`, `__la_symbol_ptr`, `__data`, `__thread_ptrs`.

## Control Flow
The test begins by splitting embedded fixtures into a temporary directory, keeping object, archive, dylib, and text-list inputs deterministic. Assembly fixtures are assembled into Mach-O objects with the requested Apple target triple. Archive members are packed with `llvm-ar` to test lazy extraction and archive-search behavior. One or more supporting dylibs are linked first so the main invocation can exercise load commands or symbol resolution against them. The produced Mach-O is inspected with object tools rather than executed, making binary layout and metadata the observable behavior. FileCheck prefixes drive separate assertions: `MAPFILE`, `STRIPPED`, `ICF`, `REQUIRES`, `RUN`, `CHECK`, `CHECK-NEXT`, `CHECK-DAG`, `CHECK-EMPTY`, `STRIPPED-LABEL`.

## Dependencies
Tool dependencies visible in the file include `split-file`, `llvm-mc`, `llvm-ar`, `llvm-objdump`, `FileCheck`, `not`. Lit feature constraints include `x86`. Embedded split-file fixtures include `foo.s`, `test.s`, `c-string-literal.s`, `baz.s`.

## Integration Points
The test integrates input-section layout, symbol resolution, archive extraction, LTO materialization, and the map-file writer. Its output is consumed by tooling and developers who need stable attribution from output addresses back to inputs.

## Risks
Map-file tests are sensitive to layout, ICF, literal merging, archive extraction, and symbol stripping choices.

## Test and Build Signals
The file contains 182 lines and 20 lit RUN command(s). Validation is primarily through `FileCheck` prefixes `MAPFILE`, `STRIPPED`, `ICF`, `REQUIRES`, `RUN`, `CHECK`, `CHECK-NEXT`, `CHECK-DAG`, `CHECK-EMPTY`, `STRIPPED-LABEL`, `STRIPPED-DAG`, `ICF-DAG`. It only runs when lit features match `x86`. Build signals come from `llvm-mc` assembly, `%lld` linking, and post-link inspection.
