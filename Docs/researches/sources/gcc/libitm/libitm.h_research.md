# Research: sources/gcc/libitm/libitm.h

## Purpose
Declares libitm's public ABI exposed to compiler-generated transactional code and to low-level runtime callers.

## Important APIs/Data Structures
Defines enums `_ITM_abortReason`, `_ITM_transactionState`, `_ITM_howExecuting`, `_ITM_codeProperties`, and `_ITM_actions`; struct `_ITM_srcLocation`; transaction IDs; memory-management hooks; clone-table functions; exception hooks; and the full `_ITM_R*`, `_ITM_W*`, `_ITM_L*`, `memcpy`, `memmove`, and `memset` ABI.

## Control Flow
The header does not implement flow, but it fixes the compiler/runtime contract: begin, abort, commit, change mode, register user actions, perform barriers, and query state.

## Dependencies
Uses standard integer headers and compiler attributes such as `transaction_pure`, `regparm`, `noreturn`, and platform-specific vector typedefs.

## Integration Points
Included by dispatch/runtime implementation files and by tests such as `cancel.c`, `clone-1.c`, `dropref*.c`, `memcpy-1.c`, `memset-1.c`, and `notx.c`.

## Risks
This is ABI-defining surface area. Any enum drift, signature mismatch, or missing barrier variant would break compiler-generated code or symbol compatibility.

## Test/Build Signals
The listed tests directly exercise `_ITM_inTransaction`, `_ITM_getTransactionId`, `_ITM_dropReferences`, clone lookup, and transactional memory-transfer entrypoints.
