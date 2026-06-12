# Research: sources/llvm-project/flang/tools/f18-parse-demo/f18-parse-demo.cpp

## Purpose
Implements a parser demo/legacy driver that can parse Fortran sources, dump or unparse parse trees, optionally run another compiler, and link produced relocatables.

## Important APIs/Data Structures
Important structures include `DriverOptions`, global cleanup state, argument-list helpers, `Exec`, `RunOtherCompiler`, `Link`, and `main`. Options capture source form, preprocessing, timing, dump/unparse behavior, include paths, and external compiler/linker choices.

## Control Flow
`main` parses driver options, configures parser/language defaults, processes input files, reports parse diagnostics, optionally emits dumps/unparsed source, and can call external compiler/linker steps through `Exec` and `Link`.

## Dependencies
Depends on Flang parser, provenance, messages, unparse/dump support, language feature/default-kind options, and LLVM filesystem/program/raw-stream utilities. It uses `stub-evaluate.cpp` to avoid linking the full evaluator.

## Integration Points
Integrated as a developer/demo tool rather than the production driver. It is useful for parser-level experiments and tests that only need syntax/provenance behavior.

## Risks
Risks include stale behavior compared with `flang`, shelling out to external tools, cleanup of temporary files, and limited semantic/evaluate support due to stubs.

## Test/Build Signals
Build signal is the `f18-parse-demo` target linking with parser/support only. Test signal is successful parsing/dumping/unparsing of representative Fortran sources.
