# Research: sources/llvm-project/compiler-rt/test/tsan/Darwin/external-lib.cpp

## Purpose
tests ThreadSanitizer behavior for `external-lib`; lit directives include RUN. Source comments indicate: This file is used from other tests..

## Important APIs/Data Structures
Targeted APIs/symbols: `dlsym`, `malloc`, `__tsan_external_register_tag`, `__tsan_external_assign_tag`, `__tsan_external_read`, `__tsan_external_write`. Local functions/classes: `InitializeLibrary()`, `ObjectRead(MyObject *ref)`, `ObjectWrite(MyObject *ref, long val)`, `ObjectWriteAnother(MyObject *ref, long val)`. Data structures/globals detected: `MyObject`, `_val`, `_another`.

## Control Flow
Defined entry/helper units include `InitializeLibrary()`, `ObjectRead(MyObject *ref)`, `ObjectWrite(MyObject *ref, long val)`, `ObjectWriteAnother(MyObject *ref, long val)`. Control flow notable for runtime symbol lookup.

## Dependencies
direct includes/imports: `<dlfcn.h>`, `<stdio.h>`, `<stdlib.h>`; Darwin/Objective-C system frameworks or runtime; ThreadSanitizer runtime and race detector instrumentation.

## Integration Points
Integration is through the build/test runner that selects this source based on path, suffix, and target features.

## Risks
platform availability and OS-version differences; allocator-size/alignment assumptions across runtimes.

## Test/Build Signals
Source size: 68 lines, 1870 bytes. Directive mix: 1 `RUN`. Representative lines: `RUN: true`.
