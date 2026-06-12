# Research: sources/linux/crypto/hash.h

## Purpose
- Provides a tiny local internal header for the crypto hash frontend implementation.
- Its role is to bridge the generic internal hash declarations with the local crypto core internals used under `sources/linux/crypto/`.

## Important APIs/Data Structures
- Re-exports `<crypto/internal/hash.h>`, pulls in the local `internal.h`, declares `extern const struct crypto_type crypto_shash_type`, and prototypes `hash_prepare_alg()`.
- The only substantive interface here is that callers can prepare a `struct hash_alg_common` for registration and access the shared shash frontend type object.

## Control Flow
- The header contains no executable control flow; its effect is compile-time by ensuring hash frontend code sees the right local core declarations.
- Any runtime behavior described by this file happens indirectly when source files include it and later call `hash_prepare_alg()` or use `crypto_shash_type` during algorithm registration.

## Dependencies
- Depends on the in-tree crypto core layering: it intentionally includes the public-ish internal hash header and then the local `sources/linux/crypto/internal.h` instead of only public crypto headers.
- The declared symbols must match the corresponding implementation units elsewhere in the crypto directory, or registration/link failures will follow.

## Integration Points
- Serves as an internal coordination point for hash frontend implementation files inside the crypto subsystem.
- It helps keep the hash registration path aligned with the local crypto core types rather than forcing each implementation file to duplicate declarations.

## Risks
- Because the header is minimal, stale declarations are the main risk: mismatches between this header and the actual `crypto_shash_type` / `hash_prepare_alg()` implementation would only surface at build time.
- Its local include of `internal.h` also means layering changes in the crypto core can ripple here even though the file itself has almost no logic.

## Test/Build Signals
- The build is the signal here: successful compilation and linking of hash frontend sources show the declarations still match reality.
- There are no tests or runtime hooks in the header itself.
