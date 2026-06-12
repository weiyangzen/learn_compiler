# Research: sources/linux/crypto/asymmetric_keys/verify_pefile.h

## Purpose
Defines shared PE-verification parser state and declares the Microsoft code-signing content parser entry point.

## Important APIs/data structures
- `struct pefile_context`:
  - PE layout fields such as `header_size`, checksum offset, certificate directory offset, section count, signature offset/length.
  - Pointers to PE section headers.
  - Microsoft content payload fields `digest`, `digest_len`, and `digest_algo`.
- `mscode_parse()`: external parser callback declaration used during PKCS#7 verification.
- Debug macros `kenter()` and `kleave()`.

## Control flow
- No logic is implemented here.
- `verify_pefile.c` fills the PE layout fields, then `mscode_parser.c` fills the digest-related fields.

## Dependencies
- Pulls in PKCS#7 and hash-info interfaces plus PE section-header definitions.

## Integration points
- Shared internal contract between `verify_pefile.c` and `mscode_parser.c`.
- The digest fields are the handoff point from Authenticode content parsing to canonical PE digest recomputation.

## Risks
- Cross-file invariants are important: field ownership and lifetime for `digest` must remain consistent between parser and verifier.

## Test/build signals
- Build signal: internal header for signed PE verification support.
- No standalone runtime or selftest behavior.
