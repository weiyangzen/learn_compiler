# Research: sources/linux/include/linux/unwind_user_types.h

## Purpose
This header defines common data structures and type bits for user-space stack unwinding.

## Important APIs/Data Structures
`enum unwind_user_type_bits` and `enum unwind_user_type` describe available unwind methods, currently frame-pointer based. `struct unwind_stacktrace` holds output entries. `struct unwind_user_frame` describes CFA, return-address, and frame-pointer offsets. `struct unwind_user_state` tracks IP, SP, FP, selected method, available methods, and walk status.

## Control Flow
No functions are defined. Walk implementations update `unwind_user_state` from topmost frame toward completion.

## Dependencies
It includes `linux/types.h`.

## Integration Points
Architecture unwind code and generic callers share these types when passing state and output buffers.

## Risks
Incorrect offsets or state transitions can produce bad stack traces or faulting memory reads. Additional unwind methods must preserve priority ordering.

## Test/Build Signals
Signals include stacktrace collection tests, architecture unwind builds, and validation for maximum entry handling and done/topmost transitions.
