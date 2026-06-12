# Research: sources/linux/drivers/gpu/drm/i915/gt/selftest_rc6.h

## Purpose
This header declares the RC6 live selftest functions for registration by i915 selftest code.

## Important APIs/data structures
- `int live_rc6_ctx_wa(void *arg);`
- `int live_rc6_manual(void *arg);`
- Include guard: `SELFTEST_RC6_H`.

## Control flow
The header has no runtime control flow. It supplies prototypes for the implementations in `selftest_rc6.c`, both accepting a generic `void *` argument that is interpreted as GT state by the implementation.

## Dependencies
- No concrete type definitions are needed in this header because the API uses `void *`.

## Integration points
- Lets other selftest registration units reference the RC6 tests without including RC6 internals.

## Risks
- Because the argument is untyped, callers must pass the expected GT pointer shape; the compiler cannot enforce it from this header.
- Prototype drift would cause build failures or mismatched registration.

## Test/build signals
- Build signal: successful inclusion by RC6 selftest registration code and matching definitions in `selftest_rc6.c`.
