# Research: sources/linux/tools/testing/selftests/powerpc/dexcr/dexcr.c

## Purpose
Shared DEXCR helper implementation for probing DEXCR availability, prctl aspect support, and hash instruction behavior.

## Important APIs/Data Structures
Defines signal-jump handling, `dexcr_exists`, `pr_which_to_aspect`, `pr_get_dexcr`, `pr_set_dexcr`, aspect support/editability helpers, `hashchk_triggers`, `get_dexcr`, `await_child_success`, `hashst`, `hashchk`, and `do_bad_hashchk`.

## Control Flow
Probes hardware by attempting SPR reads under SIGILL protection, wraps prctl calls, reads DEXCR/HDEXCR readonly SPRs, waits for child tests, and emits raw HASHST/HASHCHK instruction encodings through inline assembly.

## Dependencies
Depends on `dexcr.h`, `reg.h`, `utils.h`, signal/setjmp APIs, wait APIs, and PowerPC SPR/hash instruction support.

## Integration Points
Linked by DEXCR tests and helper tools as the common implementation behind the DEXCR API declared in `dexcr.h`.

## Risks
Signal-based feature probing can mask unrelated SIGILL causes if used around too much code. Raw instruction encodings and SPR numbers must stay aligned with hardware and kernel definitions.

## Test/Build Signals
Build success indicates all constants and inline asm compile. Runtime pass is indirect through dexcr/hashchk tests using these helpers successfully.
