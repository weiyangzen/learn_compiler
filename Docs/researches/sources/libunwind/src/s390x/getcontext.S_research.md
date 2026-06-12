# Research: sources/libunwind/src/s390x/getcontext.S

## Purpose
This assembly source implements low-level context save/restore or jump mechanics that cannot be expressed portably in C for `s390x`.

## Important APIs/Data Structures
Exports/labels: `_Us390x_getcontext`.

## Control Flow
Execution is linear and register-centric: the routine enters at the exported label, moves register or stack state between ABI-defined slots, and returns directly without higher-level control structures.

## Dependencies
It also depends on core libunwind cursor and accessor APIs.

## Integration Points
Downstream callers bind to `_Us390x_getcontext`.

## Risks
ABI drift is high risk because every saved offset and calling-convention assumption is encoded literally.

## Test/Build Signals
The assembly explicitly emits `.note.GNU-stack`, which is a build-hygiene signal for non-executable stack handling.
