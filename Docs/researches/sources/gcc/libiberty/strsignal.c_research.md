# Research: sources/gcc/libiberty/strsignal.c

## Purpose
Extends signal handling support by providing portable mappings among signal numbers, signal names, printable messages, and `psignal`-style output, even when the host libc is incomplete.

## Important APIs/Data Structures
Exported APIs include `signo_max`, `strsignal` when the host lacks it, `strsigno`, `strtosigno`, and `psignal` when absent. Key data structures are `struct signal_info`, the compile-time `signal_table[]`, the lazily allocated `signal_names` table, and optionally synthesized `sys_siglist`/`sys_nsig` storage.

## Control Flow
`init_signal_tables` computes the maximum signal value referenced in `signal_table`, allocates name/message tables, and fills them from the static entries. `signo_max` returns the largest useful index across both tables. `strsignal` validates range and either returns the host/synthesized message, a fallback `"Signal <n>"`, or `NULL` for out-of-range values. `strsigno` does the same for symbolic names. `strtosigno` performs a linear reverse lookup over `signal_names`, and `psignal` prints either an unknown-signal message or the message text to `stderr`.

## Dependencies
Includes `config.h`, `ansidecl.h`, `libiberty.h`, `stdio.h`, `signal.h`, optional `stdlib.h`, and optional `string.h`. It temporarily hides any host `sys_siglist` declaration behind preprocessor macros to avoid type mismatches.

## Integration Points
The module is useful for diagnostics, signal-reporting utilities, and tests that want stable signal names independent of libc coverage. It also mirrors the architecture of `strerror.c`, giving libiberty a consistent errno/signal translation story.

## Risks
As with `strerror.c`, allocation failure during lazy initialization is tolerated silently. The message/name coverage depends on which signal macros exist at compile time. Reverse lookup is linear. Returned fallback strings share static storage. `psignal` only prints a best-effort message and does not surface initialization failure.

## Test/Build Signals
The file includes a `#ifdef MAIN` dump program that enumerates all known signal mappings for manual verification. There is no dedicated automated testsuite file in the provided set.
