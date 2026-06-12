# Research: sources/linux/tools/testing/selftests/powerpc/tm/tm.h

## Purpose
Shared HTM capability and TEXASR/tcheck helper header for transactional memory selftests. This file has 132 lines and is part of the scoped PowerPC selftest subset.

## Important APIs/Data Structures
Functions/entry points: `have_htm`, `have_htm_nosc`, `htm_is_synthetic`, `failure_code`, `failure_is_persistent`, `failure_is_syscall`, `failure_is_unavailable`, `failure_is_reschedule`, `failure_is_nesting`, `tcheck`, `tcheck_doomed`, `tcheck_active`, `tcheck_suspended`, `tcheck_transactional`. Key macros/constants: `_SELFTESTS_POWERPC_TM_TM_H`, `TM_RETRIES`.

## Control Flow
The header has no standalone runtime path. Callers include it to obtain constants, prototypes, inline helpers, or validation routines that are executed from neighboring tests.

## Dependencies
Explicit includes/imports: `stdbool.h`, `asm/tm.h`, `utils.h`, `reg.h`. Additional dependencies: HTM instructions, `<asm/tm.h>`, and local TM helpers.

## Integration Points
Integrates with the transactional-memory kselftest suite, shared TM helpers, and assembly snippets that create precise active, suspended, abort, and signal-return states.

## Risks
HTM availability varies by processor, compatibility mode, and synthetic TM behavior.

## Test/Build Signals
Build success of including tests is the primary signal; there is no standalone binary for this header. TM abort causes and `TEXASR`/`tcheck` state are important runtime signals.
