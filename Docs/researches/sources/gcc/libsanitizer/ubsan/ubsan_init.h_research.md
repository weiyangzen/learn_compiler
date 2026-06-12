# Research: sources/gcc/libsanitizer/ubsan/ubsan_init.h

## Purpose
Declares the public initialization entry points for the UBSan runtime and the helper that returns its tool name.

## Important APIs/Data Structures
- Key macros/constants: `UBSAN_INIT_H`.

## Control Flow
The header exposes the three supported initialization modes: explicit standalone init, lazy standalone init, and plugin init under a parent tool.

## Dependencies
Important compile/runtime gates: `UBSAN_INIT_H`.

## Integration Points
It is included by diagnostics, signal setup, and platform startup helpers that need to ensure UBSan is ready before emitting reports or installing interceptors.

## Risks
The primary risk is misuse of the wrong initialization mode by callers embedding UBSan. The separate APIs encode real lifecycle differences that should not be collapsed casually.

## Test/Build Signals
Its signal is whether all runtime units can agree on one initialization API surface.
