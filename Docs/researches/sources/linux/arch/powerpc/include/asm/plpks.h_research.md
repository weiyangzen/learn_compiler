# Research: sources/linux/arch/powerpc/include/asm/plpks.h

## Purpose
Defines the pSeries Platform KeyStore (PLPKS) interface used to manage firmware-backed secure objects such as signed variables, wrapped objects, and platform-owned configuration data.

## Important APIs/data structures
- Policy/algorithm/ownership macros `PLPKS_*` describe supported object properties, signature algorithms, OS metadata, and owner ids.
- `struct plpks_var`, `struct plpks_var_name`, and `struct plpks_var_name_list` define object payload and enumeration shapes.
- APIs cover signed update, write/remove/read by owner class, capability queries, password/object-size queries, FDT population, wrapping-key generation, and wrap/unwrap operations.
- Non-PLPKS builds get stubbed `plpks_is_available()`/`plpks_populate_fdt()` style fallbacks.

## Control flow
Callers first query availability and platform capabilities, then perform variable reads/writes or wrapping operations through the exported functions. Early boot may initialize device-tree state and later publish config links.

## Dependencies
Depends on Linux types, lists, kobjects, and `CONFIG_PSERIES_PLPKS` feature gating.

## Integration points
Used by pSeries secure-boot, firmware configuration, and wrapped-object management code.

## Risks
This is a security-sensitive firmware storage interface. Policy bits, object-size limits, and wrap/unwrap semantics must stay aligned with firmware expectations.

## Test/build signals
Signals include pSeries PLPKS-enabled builds, availability/capability queries, variable CRUD, and object wrapping flows.
