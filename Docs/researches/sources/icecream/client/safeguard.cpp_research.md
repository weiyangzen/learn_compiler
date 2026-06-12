# Research: sources/icecream/client/safeguard.cpp

## Purpose
This file implements a simple recursion safeguard that prevents Icecream masquerade mode from repeatedly invoking itself as if it were the real compiler. It uses an environment variable counter instead of process-local state so the protection survives `exec`.

## Important APIs/Data Structures
The exported functions are `dcc_recursion_safeguard()` and `dcc_increment_safeguard(SafeguardStep step)`. State is carried in the `_ICECC_SAFEGUARD` environment variable and mirrored in the static integer `dcc_safeguard_level`.

## Control Flow
`dcc_recursion_safeguard()` reads `_ICECC_SAFEGUARD`, parses it with `atoi`, and normalizes invalid nonzero strings to a level of `1`. `dcc_increment_safeguard()` increments the stored level by the caller-provided step, writes the single-character result back into the environment with `setenv`, and logs an error if that update fails.

## Dependencies
This file depends on `client.h` for the `SafeguardStep` enum and `logging.h` for error reporting. It otherwise uses only standard C library environment APIs.

## Integration Points
`main.cpp` queries the current safeguard level during startup and aborts with `EXIT_RECURSION` when it reaches `SafeguardMaxLevel`. `local.cpp` increments the safeguard in forked children before invoking either the compiler or a custom command so recursive launches are detectable across client invocations.

## Risks
The implementation stores the level in a single ASCII digit buffer, so it assumes the effective safeguard range stays small. If enum values or max levels ever grow beyond that assumption, the encoding will truncate or misrepresent the counter.

## Test/Build Signals
There are no direct tests in the file, but the runtime signal is straightforward: recursive invocation produces a user-visible error from `main.cpp`. Logging on `setenv` failure is the only local observability hook inside this unit.
