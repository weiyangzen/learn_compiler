# Research: sources/gcc/libitm/config/sparc/sjlj.S

## Purpose
Implements SPARC transactional entry and longjmp restoration in assembly. It saves only the state required by libitm’s SPARC jump-buffer contract and relies on SPARC register-window semantics during restoration.

## Important APIs/Data Structures
Exports `_ITM_beginTransaction` and hidden `GTM_longjmp`, defines field offsets `JB_CFA` and `JB_PC`, and uses stack constants such as `FRAME_SIZE` and `JB_OFFSET`. The saved layout matches `config/sparc/target.h`.

## Control Flow
The begin stub creates a frame, stores the caller CFA and return PC into a stack-resident jump buffer, and calls `GTM_begin_transaction`. `GTM_longjmp` performs `flushw`, reconstructs the frame pointer/CFA from the buffered value, reloads the saved PC, and returns to the continuation using `restore`.

## Dependencies
Depends on `asmcfi.h`, SPARC 32-bit vs 64-bit stack-bias conventions, and the `gtm_jmpbuf` definition in `config/sparc/target.h`. The generic runtime consumes the prepared jump buffer when entering transactions.

## Integration Points
This file is the SPARC implementation of the public begin-transaction entry point and abort restoration helper. It integrates SPARC register-window behavior into libitm’s otherwise generic setjmp/longjmp model.

## Risks
SPARC windowed registers and stack-bias handling are architecture-specific and easy to break if the frame formulas drift. Since only minimal state is stored, any hidden ABI dependency not captured here would cause subtle restoration bugs.

## Test/Build Signals
Builds on both 32-bit and 64-bit SPARC are useful. Runtime abort tests that force `GTM_longjmp` are the meaningful signal for correctness.
