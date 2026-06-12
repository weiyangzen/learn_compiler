# Research: sources/llvm-project/lld/test/MachO/sub-library.s

## Purpose
Tests `-sub_library` handling, transitive sub-library graphs, `LC_REEXPORT_DYLIB`, and `NO_REEXPORTED_DYLIBS` header flags. The file is a lit-style regression test for Mach-O sub-library and reexport load commands.

## Important APIs/Data Structures
`-sub_library`, `-install_name`, `LC_REEXPORT_DYLIB`, dylib header flags, symbol binding, and `llvm-otool` load/header dumps. Source-local sections include None called out explicitly in this source. Source-local symbols/directives include `_main`.

## Control Flow
The test builds libhello, libgoodbye reexporting hello, and libsuper reexporting goodbye, then links consumers and checks headers, load commands, and symbol resolution.
The RUN pipeline has 74 command lines; it starts with `rm -rf %t; mkdir -p %t` and finishes with `%lld -lSystem -o %t/hello -L%t %t/libgoodbye5.dylib %t/sub-library.o`.

## Dependencies
Requires x86 and uses `%p/Inputs` assembly files, `llvm-mc`, `%lld`, `llvm-otool`, and FileCheck.
Additional source-local dependency signals: constraints: REQUIRES: x86; tools: `llvm-mc`, `%lld`, `llvm-otool`, `FileCheck`, `llvm-objdump`.

## Integration Points
Covers DylibFile dependency metadata and reexport propagation.
It integrates with the LLVM lit test harness through `RUN:` substitutions and `FileCheck` expectations rather than through production code entry points in this file.

## Risks
Incorrect sub-library metadata can prevent transitive symbol lookup or emit wrong load commands.
Because this is a regression test, the main maintenance risk is that broad linker layout or diagnostic changes can require carefully auditing expected output rather than mechanically updating checks.

## Test/Build Signals
Header/load-command FileCheck prefixes and consumer binding checks validate the graph.
Additional signals: check prefixes: `HELLO-HEADERS`, `MISSING-FRAMEWORK`, `MISSING-REEXPORT`, `MISSING-SUB-LIBRARY`, `NOTFOUND`, `NOTFOUND2`, `REEXPORT-DOUBLE`, `REEXPORT-HEADERS`; sample expected output: `REQUIRES: x86`; `RUN: rm -rf %t; mkdir -p %t`; `RUN: llvm-mc -filetype=obj -triple=x86_64-apple-darwin %p/Inputs/libhello.s \`.
