# Research: sources/gcc/libphobos/libdruntime/config/s390/get_tls_offset.S

## Purpose
This file is a thin compatibility wrapper that reuses the System z TLS offset helper for the 31-bit s390 build.

## Important APIs/data structures
- It does not define new APIs itself; it includes `../systemz/get_tls_offset.S`.
- Effective exported symbol comes from the included file: `__ibmz_get_tls_offset`.

## Control flow
- No distinct control flow in this wrapper.
- Build-time inclusion delegates all logic to the shared System z implementation.

## Dependencies
- Depends entirely on `config/systemz/get_tls_offset.S`.
- Included only when the druntime CPU conditional resolves to `s390`.

## Integration points
- Allows one implementation to serve both `s390` and `s390x` multilib cases while keeping build file selection distinct.
- Selected by `DRUNTIME_CPU_S390` in druntime build rules.

## Risks
- Because it is only an include wrapper, platform-specific differences can be easy to miss if future 31-bit behavior diverges from the shared implementation.
- Debugging symbol/source attribution may point into the shared file rather than this wrapper.

## Test/build signals
- Main signal is structural: the file exists so the build can treat `s390` as a separate source path while sharing implementation.
- Successful assembly implicitly validates that the included shared helper is compatible with the selected multilib.
