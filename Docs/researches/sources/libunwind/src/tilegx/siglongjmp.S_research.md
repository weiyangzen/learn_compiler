# Research: sources/libunwind/src/tilegx/siglongjmp.S

## Purpose
This assembly source implements low-level context save/restore or jump mechanics that cannot be expressed portably in C for `tilegx`.

## Important APIs/Data Structures
Exports/labels: `_UI_siglongjmp_cont`, and `_UI_longjmp_cont`.

## Control Flow
Execution is linear and register-centric: the routine enters at the exported label, moves register or stack state between ABI-defined slots, and returns directly without higher-level control structures.

## Dependencies
Dependencies are minimal and mostly come from adjacent libunwind headers.

## Integration Points
Downstream callers bind to `_UI_siglongjmp_cont`, and `_UI_longjmp_cont`.

## Risks
ABI drift is high risk because every saved offset and calling-convention assumption is encoded literally. Jump-buffer layout assumptions are platform-sensitive and can break if compiler or libc conventions change.

## Test/Build Signals
