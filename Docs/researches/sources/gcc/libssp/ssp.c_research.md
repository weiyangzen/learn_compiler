# Research: sources/gcc/libssp/ssp.c

## Purpose
Implements the core libssp runtime: initialization of the stack canary, fatal reporting for stack smashing or checked-buffer overflows, and the exported fail entry points used by every fortify wrapper.

## Important APIs/data structures
- Global `uintptr_t __stack_chk_guard` holds the process-wide canary value.
- Constructor `__guard_setup()` seeds the guard from Windows CryptoAPI or `/dev/urandom`, then falls back to a terminator canary.
- Internal `fail(const char *msg1, size_t msg1len, const char *msg3)` handles reporting and nonreturning termination.
- Exported `__stack_chk_fail()`, `__chk_fail()`, and optionally hidden `__stack_chk_fail_local()`.

## Control flow
At load time, the constructor exits early if the guard is already initialized. Otherwise it tries platform-specific randomness, then falls back to a canary with `0`, newline, and `0xff` marker bytes. On failure paths, `fail()` tries to open `_PATH_TTY` and write a message containing `__progname`; if no tty is available and syslog support exists, it emits a critical syslog message instead. It then enters an infinite escalation loop attempting `__builtin_trap()`, a deliberate invalid memory write, and finally `_exit(127)`, ensuring process death even with blocked signals.

## Dependencies
Depends on `config.h` feature tests for headers and platform choices, standard headers for I/O and string handling, optional Windows CryptoAPI, optional syslog, and GCC builtins such as `__builtin_trap`.

## Integration points
Every checked wrapper in `*-chk.c` ultimately calls `__chk_fail()` on detected overflow. Compiler-inserted stack protector epilogues call `__stack_chk_fail()` or the hidden local alias. `configure.ac` controls the hidden-visibility variant through `HAVE_HIDDEN_VISIBILITY`.

## Risks
The constructor and fail path are intentionally low-level and bypass stdio, which is correct for compromised-process scenarios but makes behavior platform-sensitive. Randomness acquisition can fail silently into the weaker terminator canary. The direct tty/syslog reporting path also assumes minimal libc services remain usable during corruption.

## Test/build signals
Build signals include successful compilation on both POSIX and Windows variants and conditional inclusion of syslog or visibility support. Runtime signals include nonzero canary initialization, correct fallback when entropy is unavailable, and unmistakable process termination plus diagnostic output when `__stack_chk_fail()` or `__chk_fail()` is invoked.
