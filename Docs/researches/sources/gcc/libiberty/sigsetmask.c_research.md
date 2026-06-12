# Research: sources/gcc/libiberty/sigsetmask.c

## Purpose
This file supplies a compatibility implementation of the old BSD `sigsetmask` API on systems that provide `sigprocmask` with `SIG_SETMASK`. It is a narrow shim rather than a faithful emulation.

## Important APIs and Data Structures
Exported function:
- `int sigsetmask(int set)`

Local state:
- `sigset_t new_sig`
- `sigset_t old_sig`

The file also declares `abort()` explicitly with `ATTRIBUTE_NORETURN`.

## Control Flow
- Initialize an empty `new_sig` set.
- If the caller passes anything other than `0`, call `abort()` because the file does not know how to translate the legacy bitmask representation into a modern `sigset_t`.
- Otherwise call `sigprocmask(SIG_SETMASK, &new_sig, &old_sig)`.
- Return the constant `1` as a placeholder old mask value.

The implementation only exists when `SIG_SETMASK` is defined.

## Dependencies
- Includes `ansidecl.h`, `<sys/types.h>`, and `<signal.h>`.
- Uses `sigemptyset` and `sigprocmask`.

## Integration Points
- Provides a link-time compatibility symbol for older code expecting `sigsetmask`.
- In practice it only supports the "clear all blocked signals" use case.

## Risks
- The implementation is intentionally incomplete: any nonzero mask aborts the process.
- The returned old mask is fake (`1`), so code relying on historical restore semantics cannot work correctly.
- There is no error handling around `sigprocmask`, so failures are ignored.

## Test and Build Signals
- The comments contain `FIXME` markers documenting that translation and return-value behavior are known deficiencies.
- Build visibility is conditional on `SIG_SETMASK`, which limits the shim to platforms with the expected modern API pieces.
- Any meaningful test coverage should treat this as a restricted compatibility stub, not a full BSD semantics implementation.
