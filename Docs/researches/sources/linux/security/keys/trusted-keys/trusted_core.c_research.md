# Research: sources/linux/security/keys/trusted-keys/trusted_core.c

## Purpose
Implements the generic `trusted` key type and dispatches sealing, unsealing, and random generation to the selected trust source. It owns keyctl datablob parsing, payload allocation, updates, reads, and provider selection.

## Important APIs and Data Structures
- `key_type_trusted` registers `.instantiate`, `.update`, `.destroy`, `.describe`, and `.read`.
- `trusted_key_sources[]` maps provider names to `struct trusted_key_ops`.
- Static calls `trusted_key_seal`, `trusted_key_unseal`, and `trusted_key_get_random` avoid indirect-call overhead after provider selection.
- `datablob_parse()` recognizes `new`, `load`, and `update`.
- `trusted_key_payload` stores plain key bytes, sealed blob, lengths, and migratable state.

## Control Flow
`trusted_instantiate()` copies userspace data, parses command and primary argument, then either unseals a loaded hex blob or generates random key bytes and seals them. `trusted_update()` requires an existing positive migratable key, parses `update`, copies the old key into a new payload, reseals it, swaps under RCU, and schedules old payload cleanup. `trusted_read()` hex-encodes the sealed blob. `init_trusted()` walks enabled sources, honors `trusted.source` and `trusted.rng`, initializes the first usable backend, and updates static calls.

## Dependencies
Depends on trusted provider headers, `keys/user-type.h` for description formatting, key type APIs, random APIs, parser helpers, hex helpers, RCU, and static calls.

## Integration Points
Providers register the same `key_type_trusted` in their `.init()` callback. The encrypted key subsystem depends on this module loading even when no trust source is present, so `-ENODEV` from all providers is normalized to success.

## Risks
Provider selection is order-dependent when `trusted.source` is unset. Update is allowed only when the existing payload is migratable. Payloads contain sensitive key material and must continue using sensitive frees. The core assumes provider callbacks are installed before any trusted-key operation reaches static calls.

## Test/Build Signals
Build depends on `CONFIG_TRUSTED_KEYS` and at least provider declarations. Runtime tests should cover `keyctl add trusted ... "new <len>"`, `load <hexblob>`, `update`, `trusted.rng=kernel`, unsupported RNG errors, and provider fallback when a backend returns `-ENODEV`.
