# Research: sources/llvm-project/compiler-rt/test/shadowcallstack/minimal_runtime.h

## Purpose
provides shared test declarations/helpers for `shadowcallstack` tests; notable runtime/API touchpoints include `mmap`. Source comments indicate: A shadow call stack runtime is not yet included with compiler-rt, provide a minimal runtime to allocate a shadow call stack and assign an architecture-specific register to point at it..

## Important APIs/Data Structures
Targeted APIs/symbols: `mmap`. Local functions/classes: `__shadowcallstack_init()`.

## Control Flow
Defined entry/helper units include `__shadowcallstack_init()`. Execution is mostly linear: configure inputs, invoke the targeted API, then rely on assertions, exit status, or FileCheck patterns.

## Dependencies
direct includes/imports: `<stdlib.h>`, `<sys/mman.h>`, `<sys/prctl.h>`, `"libc_support.h"`; ShadowCallStack compiler/runtime support.

## Integration Points
This header is shared by neighboring tests and must remain compatible with multiple sanitizer configurations.

## Risks
behavior can change when shared compiler-rt lit defaults or sanitizer options change.

## Test/Build Signals
Source size: 36 lines, 982 bytes. No inline lit directives were found; behavior is driven by the containing lit configuration or included as helper/build input.
