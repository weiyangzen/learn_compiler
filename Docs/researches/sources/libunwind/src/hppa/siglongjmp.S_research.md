# Research: sources/libunwind/src/hppa/siglongjmp.S

## Purpose
Provides placeholder continuation symbols for HPPA longjmp/siglongjmp support.

## Important APIs/Data Structures
Defines `_UI_siglongjmp_cont` and `_UI_longjmp_cont`.

## Control Flow
The current implementation is a dummy: it emits a build-time `#warning fix me` and immediately returns via `%rp`.

## Dependencies
No additional headers are used beyond the assembler environment and optional GNU-stack note emission on Linux.

## Integration Points
These symbols likely exist so other parts of libunwind or the runtime can link against expected HPPA continuation labels, even though the real behavior is not yet implemented.

## Risks
This file is explicitly incomplete. Any feature depending on real longjmp continuation semantics will not work correctly on HPPA.

## Test/Build Signals
The `#warning` is the main signal. Runtime reliance on these continuations should be considered unsupported until implemented.
