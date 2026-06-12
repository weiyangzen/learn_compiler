# Research: sources/gcc/libitm/config/s390/sjlj.S

## Purpose
Implements the s390 and s390x transactional begin and longjmp assembly bridge for libitm. It captures the preserved register state needed by the generic runtime to restart or abort transactions correctly.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`. The assembly saves general registers, stack state, and floating-point register state in the layout described by `config/s390/target.h`, with separate 31-bit and 64-bit code paths.

## Control Flow
`_ITM_beginTransaction` allocates a frame large enough for a jump buffer plus saved register area, stores preserved state, and calls `GTM_begin_transaction`. `GTM_longjmp` restores the saved state from the supplied `gtm_jmpbuf`, uses the first argument as the resumed return value, and branches back to the interrupted continuation.

## Dependencies
Depends on s390 calling conventions and the exact `gtm_jmpbuf` layout in `config/s390/target.h`. The generic transaction engine in `beginend.cc` relies on the second argument built here when entering a transaction.

## Integration Points
This file is the architecture-specific implementation of the public `_ITM_beginTransaction` ABI on s390. It also supports abort recovery and restart by restoring the software-saved execution context.

## Risks
The file supports both 31-bit and 64-bit modes, which increases the chance of one code path drifting. Because floating-point save ranges differ between s390 and s390x, layout mismatches can be highly mode-specific.

## Test/Build Signals
Assembly builds for both s390 and s390x are the main build signal. Runtime abort and restart tests validate that the context image matches the target header.
