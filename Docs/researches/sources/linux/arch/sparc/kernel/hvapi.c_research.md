# Research: sources/linux/arch/sparc/kernel/hvapi.c

## Purpose
Manages negotiated sun4v hypervisor API versions. It tracks per-group registrations, negotiates versions with the hypervisor, handles legacy pre-API fallbacks, and releases API groups when the last user unregisters.

## Important APIs/Data Structures
- `struct api_info` stores API group id, negotiated major/minor version, reference count, and flags such as `FLAG_PRE_API`.
- `api_table[]` enumerates supported HV groups.
- Exported interfaces are `sun4v_hvapi_register()`, `sun4v_hvapi_unregister()`, `sun4v_hvapi_get()`, and `sun4v_hvapi_init()`.

## Control Flow
- `sun4v_hvapi_register()` finds the table entry under `hvapi_lock`.
- If the group is already registered, it only succeeds when the major version matches, returning the existing minor version.
- Otherwise it calls `sun4v_set_version()` to negotiate with the hypervisor; if the trap is unsupported and the entry is marked `FLAG_PRE_API`, it synthesizes version `1.0`.
- Successful registrations increment `refcnt`; `sun4v_hvapi_unregister()` decrements and resets the hypervisor version to `0.0` on last release.
- `sun4v_hvapi_init()` requires successful negotiation of the base `SUN4V` and `CORE` groups and halts the PROM on failure.

## Dependencies
- Uses sun4v hypervisor calls from `<asm/hypervisor.h>` and PROM halt/print services from `<asm/oplib.h>`.

## Integration Points
- Central version broker for other sun4v subsystems, including IRQ code and reboot-data handling.
- Initialization establishes the minimum API baseline the rest of the SPARC64 sun4v platform expects.

## Risks
- Reference-counted negotiation means mismatched major-version requests fail even if the hypervisor could support both callers independently.
- The pre-API fallback intentionally treats some unsupported traps as legacy `1.0`, so callers must understand that policy.

## Test/Build Signals
- Exported symbols and successful `sun4v_hvapi_init()` are build/boot signals.
- Runtime failures appear as PROM prints followed by `prom_halt()` during early boot or as `-EINVAL` registration errors for consumers.
