# Research: sources/linux/crypto/asymmetric_keys/restrict.c

## Purpose
Implements asymmetric-key keyring restriction policies, mainly around trusting only keys signed by trusted authorities, accepting only CA or digital-signing certificates, and optionally constraining trust to specific built-in or configured CA keys.

## Important APIs/data structures
- Boot parameter state: `use_builtin_keys` and `ca_keyid`.
- `ca_keys_setup()`: parses the `ca_keys=` kernel parameter.
- Restriction helpers:
  - `restrict_link_by_signature()`
  - `restrict_link_by_ca()`
  - `restrict_link_by_digsig()`
  - `restrict_link_by_key_or_keyring*()` via the shared helper `key_or_keyring_common()`
- Internal helper `match_either_id()`.

## Control flow
- Early boot `ca_keys_setup()` optionally records a required CA key ID or a “builtin only” policy.
- `restrict_link_by_signature()` checks that the incoming payload is an asymmetric key with auth IDs, optionally filters by configured CA key ID, searches for the signing key in the trust keyring, and verifies the signature.
- `restrict_link_by_ca()` and `restrict_link_by_digsig()` enforce key-usage extension flags before optionally delegating to signature-based restriction.
- `key_or_keyring_common()` supports policies where a destination keyring accepts keys only if they chain to a specific key or keyring, optionally also validating against the destination keyring itself.

## Dependencies
- Asymmetric key lookup and ID helpers from `asymmetric_type.c`.
- Signature verification from `signature.c`.
- Kernel keyring restriction infrastructure and key flags.

## Integration points
- Called through restriction objects produced by `asymmetric_lookup_restriction()` in `asymmetric_type.c`.
- Governs admission into trusted keyrings such as built-in, secondary, CA, or digital-signature-focused rings.

## Risks
- This is direct trust-policy code: mistakes change which keys may enter trusted rings.
- Behavior depends on X.509-derived key usage flags and auth IDs being populated correctly by parsers.
- The optional boot parameter path introduces environment-dependent trust restrictions.

## Test/build signals
- Build signal: part of the core `asymmetric_keys.o` object.
- Runtime signal: `__setup("ca_keys=", ca_keys_setup)` hooks into boot parameter parsing.
- No file-local selftests are present, but this logic is exercised indirectly when populating restricted keyrings.
