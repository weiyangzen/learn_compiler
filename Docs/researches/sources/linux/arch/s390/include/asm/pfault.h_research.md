# Research: sources/linux/arch/s390/include/asm/pfault.h

## Purpose
Provides the config-gated public interface for s390 pseudo page fault support.

## Important APIs/data structures
Exports the raw hooks `__pfault_init()` and `__pfault_fini()`, and the public wrappers `pfault_init()` and `pfault_fini()`.

## Control flow
`pfault_init()` checks `CONFIG_PFAULT` at compile time and either calls the real initializer or returns `-EOPNOTSUPP`. `pfault_fini()` similarly becomes a no-op when the feature is absent.

## Dependencies
Depends on `linux/errno.h` and `CONFIG_PFAULT`.

## Integration points
Used by code that wants to enable or tear down pfault support without scattering config checks.

## Risks
The thin wrapper can hide the fact that the feature is unavailable, so callers must handle `-EOPNOTSUPP` correctly. Otherwise the file is low risk.

## Test/build signals
Signals come from both pfault-enabled and pfault-disabled builds, plus successful pfault setup/teardown in environments that support it.
