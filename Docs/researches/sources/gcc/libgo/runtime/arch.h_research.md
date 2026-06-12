# Research: sources/gcc/libgo/runtime/arch.h

## Purpose
This header publishes a runtime-wide cache-line-size constant for C portions of libgo.

## Important APIs/Data Structures
The only exported item is `enum { CacheLineSize = 64 }`.

## Control Flow
There is no control flow; it is a single compile-time constant.

## Dependencies
It depends on C consumers including the header and treating `64` as a conservative default.

## Integration Points
Runtime C sources include it when they need a cache-line-sized constant but do not want to depend on per-target runtime codegen.

## Risks
The `FIXME` comment explicitly admits that this should ideally vary by architecture, so the hard-coded value is a portability compromise rather than a universally accurate fact.

## Test/Build Signals
Validation is mostly indirect: successful libgo/runtime build for supported targets plus runtime tests that exercise the exported symbol or startup path.
