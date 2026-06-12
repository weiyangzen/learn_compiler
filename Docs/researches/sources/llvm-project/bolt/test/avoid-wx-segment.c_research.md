# Research: sources/llvm-project/bolt/test/avoid-wx-segment.c

## Purpose

`sources/llvm-project/bolt/test/avoid-wx-segment.c` tests instrumentation of a shared object with init/fini hooks and verifies BOLT does not create writable-executable load segments while adding counter sections. It is a C lit test with 15 source line(s).

## Important APIs/Data Structures

- C symbols/functions: `foo`.
- Includes: none declared directly.
- Lit/BOLT options: `--fini=foo`, `--init=foo`, `--instrument`.

## Control Flow

The lit flow compiles the C file to an object, links it as a shared object with init/fini entry points, instruments it with BOLT, and inspects program headers/sections. The C runtime path is deliberately tiny; the test is about linker and BOLT segment layout rather than application behavior.

## Dependencies

Depends on the BOLT lit environment, clang, ld.lld, llvm-bolt, llvm-readelf/FileCheck where invoked, and the platform linker semantics for shared objects. Tools observed in RUN lines: `clang`, `ld.lld`, `llvm-bolt`, `llvm-readelf`, `FileCheck`.

## Integration Points

Integrates with BOLT instrumentation tests, ELF segment validation through `llvm-readelf`, and the shared-object linker path used by runtime-style BOLT checks.

## Risks

Key risks are: option spelling or default changes can invalidate the RUN pipeline; diagnostic text and disassembly formatting are intentionally checked and can cause brittle failures.

## Test/Build Signals

Primary signals are successful execution of 4 RUN directive(s) and FileCheck matches such as:
- `RWE`
- `{{[0-9]*}} .bolt.instr.counters {{$}}` Requirements: system-linux.
