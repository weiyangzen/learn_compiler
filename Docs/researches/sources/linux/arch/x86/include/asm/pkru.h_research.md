# Research: sources/linux/arch/x86/include/asm/pkru.h

## Purpose
Provides the raw PKRU bit definitions and the low-level read/write predicates used to enforce x86 protection keys at runtime.

## Important APIs/Data Structures
- `PKRU_AD_BIT`, `PKRU_WD_BIT`, and `PKRU_BITS_PER_PKEY` define the register encoding for read-disable and write-disable state per key.
- `__pkru_allows_read()` and `__pkru_allows_write()` decode a specific key's access rights from a PKRU snapshot.
- `read_pkru()`, `write_pkru()`, and `pkru_write_default()` wrap the `rdpkru`/`wrpkru` instructions with `X86_FEATURE_OSPKE` checks and avoid unnecessary writes.
- `pkru_get_init_value()` exposes the configured default register value when memory-protection keys are enabled.

## Control Flow
All runtime flow is feature-gated. If OSPKE is absent, reads return zero and writes disappear. If it is present, writes are optimized to skip `wrpkru` when the new value already matches the current register contents.

## Dependencies
- Includes: `<asm/cpufeature.h>`.
- Configuration gates visible in this header: `CONFIG_X86_INTEL_MEMORY_PROTECTION_KEYS`.
- Externally supplied state or entry points referenced directly: `extern u32 init_pkru_value`.
- Callable surface visible from this header includes `rdpkru`, `wrpkru`, `wrpkru`.

## Integration Points
- Consumed by `pgtable.h` permission checks and by higher-level pkey management code in `pkeys.h` and MM fault paths.

## Risks
- PKRU writes are privileged, per-thread state transitions; skipping the feature guard or getting the bit arithmetic wrong can deny or allow access incorrectly.

## Test/Build Signals
- Coverage should include OSPKE-enabled x86 builds and permission-check paths that exercise both read and write denial states.
