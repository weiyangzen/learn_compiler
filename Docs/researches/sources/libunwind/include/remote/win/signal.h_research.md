# Research: sources/libunwind/include/remote/win/signal.h

## Purpose
Defines a narrow Windows-side stand-in for POSIX `signal.h` so libunwind can compile remote-only or cross-target signal-context code under MSVC.

## Important APIs/Data Structures
- Includes the UCRT signal header first via `<../ucrt/signal.h>`.
- Architecture-conditioned `SIZEOF_SIGINFO` constants for Linux targets on x86_64, AArch64, and ARM.
- `siginfo_t` is represented as an opaque byte array `content[SIZEOF_SIGINFO]`.
- `sigset_t` is aliased to `long`.
- Declares `sigfillset(sigset_t *set)`.

## Control Flow
No implementations are present. The main compile-time control flow is the preprocessor choosing a `SIZEOF_SIGINFO` or failing with `#error` when the target size is unknown.

## Dependencies
- `_MSC_VER` must be defined.
- Includes companion compatibility headers `<sys/types.h>` and `<sys/ucontext.h>`.
- Assumes the cross-target Linux ABI's `siginfo_t` size is enough for opaque copying even though fields are not modeled.

## Integration Points
- Remote signal-frame parsing code can hold or copy `siginfo_t` payloads without needing full host-native struct definitions.
- Signal masking helpers can compile against `sigset_t` and `sigfillset`.

## Risks
- The representation is opaque and field-inaccessible by design, so any code that needs named `siginfo_t` members would break.
- Unknown target combinations fail compilation intentionally.
- Size-only modeling is fragile if code depends on alignment or exact internal member placement.

## Test/Build Signals
- Build signal: target triples with known `SIZEOF_SIGINFO` compile cleanly; unsupported triples should fail fast at preprocessing.
- Runtime signal: any memcpy/cast usage involving `siginfo_t` must preserve expected byte size during Windows cross-builds.
