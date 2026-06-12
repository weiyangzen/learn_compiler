# Research: sources/libunwind/src/tilegx/getcontext.S

## Purpose
This assembly source implements low-level context save/restore or jump mechanics that cannot be expressed portably in C for `tilegx`.

## Important APIs/Data Structures
Exports/labels: `_Utilegx_getcontext`. Direct includes: `offsets.h`, and `endian.h`.

## Control Flow
Execution is linear and register-centric: the routine enters at the exported label, moves register or stack state between ABI-defined slots, and returns directly without higher-level control structures.

## Dependencies
Source-level dependencies are `offsets.h`, and `endian.h`.

## Integration Points
Downstream callers bind to `_Utilegx_getcontext`.

## Risks
ABI drift is high risk because every saved offset and calling-convention assumption is encoded literally. Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
There are no inline tests here; confidence comes from successful compilation and from higher-level unwind/setjmp/exception tests reaching this backend.
