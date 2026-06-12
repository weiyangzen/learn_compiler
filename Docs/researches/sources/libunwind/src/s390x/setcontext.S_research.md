# Research: sources/libunwind/src/s390x/setcontext.S

## Purpose
This assembly source implements low-level context save/restore or jump mechanics that cannot be expressed portably in C for `s390x`.

## Important APIs/Data Structures
Exports/labels: `_Us390x_setcontext`.

## Control Flow
Execution is linear and register-centric: the routine enters at the exported label, moves register or stack state between ABI-defined slots, and returns directly without higher-level control structures.

## Dependencies
OS ABI structures and signal machinery are part of the contract.

## Integration Points
Downstream callers bind to `_Us390x_setcontext`. Signal and context structures tie the code to kernel or libc ABI layouts.

## Risks
ABI drift is high risk because every saved offset and calling-convention assumption is encoded literally. Incorrect structure offsets or signal-frame detection will corrupt cursor state instead of failing cleanly.

## Test/Build Signals
The assembly explicitly emits `.note.GNU-stack`, which is a build-hygiene signal for non-executable stack handling.
