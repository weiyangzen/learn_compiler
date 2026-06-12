# Research: sources/linux/crypto/asymmetric_keys/asymmetric_type.c

## Purpose
Implements the base `asymmetric` key type for the kernel keyring subsystem. It handles key lookup by identifiers, parser dispatch, description/match logic, restriction parsing, subtype operation dispatch, and parser registration.

## Important APIs/data structures
- Parser registry: `asymmetric_key_parsers` protected by `asymmetric_key_parsers_sem`.
- Lookup helpers: `find_asymmetric_key()`, `asymmetric_key_generate_id()`, `asymmetric_key_id_same()`, `asymmetric_key_id_partial()`, `asymmetric_key_hex_to_key_id()`.
- Key type hooks: `asymmetric_key_match_preparse()`, `asymmetric_key_preparse()`, `asymmetric_key_destroy()`, `asymmetric_key_describe()`.
- Restriction support: `asymmetric_lookup_restriction()` and `asymmetric_restriction_alloc()`.
- Operation dispatch: `asymmetric_key_eds_op()` and the internal signature verifier wrapper.
- Exported `struct key_type key_type_asymmetric`.

## Control flow
- Key creation enters through `key_type_asymmetric.preparse`, which scans registered parsers until one returns something other than `-EBADMSG`.
- Successful parser results populate subtype, key IDs, crypto payload, auth payload, and an auto-generated description.
- Key lookup can use exact (`ex:`), partial (`id:`), or distinguished-name (`dn:`) matching through `match_preparse` and iterator comparisons.
- Runtime operations such as query, verify, and encrypt/decrypt/sign dispatch through the selected subtype.
- Restriction strings are parsed into `struct key_restriction` objects that attach policy helpers from `restrict.c`.
- Module init/exit register and unregister the `asymmetric` key type itself.

## Dependencies
- Kernel keyring infrastructure (`key_type`, `keyring_search`, `generic_key_instantiate`, restrictions).
- Parser and subtype interfaces from `<keys/asymmetric-parser.h>` and `<keys/asymmetric-subtype.h>`.
- Restriction helpers implemented in `restrict.c`.

## Integration points
- Every parser in this directory, such as X.509 and PKCS#8, plugs into the parser registry exposed here.
- Consumers of trusted keys, PKCS#7 validation, and signature verification search for keys through `find_asymmetric_key()`.
- The key type is the entry point that ties payload parsing to subtype-specific crypto behavior.

## Risks
- Parser dispatch order matters because the first non-`-EBADMSG` result wins.
- Key-ID matching semantics are subtle: partial vs exact matching and multi-ID checks can affect trust resolution.
- Restriction parsing accepts serialized policies from user/kernel callers; mistakes there can open or block trust paths.

## Test/build signals
- Build signal: forms the root `asymmetric_keys.o` composite with `restrict.c` and `signature.c`.
- Runtime signal: logs parser registration/unregistration with `pr_notice`.
- No direct selftests are embedded here; correctness is exercised indirectly by parser and verification flows.
