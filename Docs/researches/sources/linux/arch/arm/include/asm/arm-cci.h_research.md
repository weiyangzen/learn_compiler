# Research: sources/linux/arch/arm/include/asm/arm-cci.h

## Purpose
Exposes a tiny policy helper indicating whether secure-only ARM CCI registers are likely accessible on the current ARM32 platform.

## Important APIs/data structures
- `platform_has_secure_cci_access()`: inline function with two configurations.

## Control flow
If `CONFIG_MCPM` is enabled, the helper returns `mcpm_is_available()`, using MCPM registration as a proxy for secure firmware/register access. Otherwise it always returns false.

## Dependencies
Conditionally depends on `asm/mcpm.h` and the MCPM runtime exported by `mcpm_entry.c`.

## Integration points
Used by CCI-related code that needs a cheap architecture-level heuristic before touching secure-only registers from ARM32.

## Risks
The comment explicitly says this is only a proxy, not reliable hardware detection. A platform could have secure CCI access without MCPM, or vice versa, so callers must treat it as a hint.

## Test/build signals
Build signal is simple conditional compilation. Runtime behavior is whether the helper tracks MCPM availability or returns false unconditionally.
