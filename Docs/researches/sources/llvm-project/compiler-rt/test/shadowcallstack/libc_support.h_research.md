# Research: sources/llvm-project/compiler-rt/test/shadowcallstack/libc_support.h

## Purpose
provides shared test declarations/helpers for `shadowcallstack` tests; notable runtime/API touchpoints include `write`. Source comments indicate: This header provides replacements for certain libc functions. It is necessary in order to safely run the tests on aarch64, because the system libc might not have been compiled with -ffixed-x18..

## Important APIs/Data Structures
Targeted APIs/symbols: `write`. Local functions/classes: `scs_strlen(const char *p)`. Data structures/globals detected: `retval`.

## Control Flow
Defined entry/helper units include `scs_strlen(const char *p)`. Control flow notable for looped exercising.

## Dependencies
direct includes/imports: `<stddef.h>`, `<stdint.h>`, `<stdio.h>`; ShadowCallStack compiler/runtime support.

## Integration Points
This header is shared by neighboring tests and must remain compatible with multiple sanitizer configurations.

## Risks
behavior can change when shared compiler-rt lit defaults or sanitizer options change.

## Test/Build Signals
Source size: 37 lines, 950 bytes. No inline lit directives were found; behavior is driven by the containing lit configuration or included as helper/build input.
