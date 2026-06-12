# Research: sources/linux/crypto/rsa_helper.c

## Purpose
Provides ASN.1/BER parsing callbacks and entry points for extracting RSA key components from serialized public and private keys. It does not perform the exponentiation itself; instead it fills a lightweight `struct rsa_key` with pointers and sizes that higher layers can later convert into MPIs.

## Important APIs/data structures
The parser callbacks `rsa_get_n()`, `rsa_get_e()`, `rsa_get_d()`, `rsa_get_p()`, `rsa_get_q()`, `rsa_get_dp()`, `rsa_get_dq()`, and `rsa_get_qinv()` validate sizes and assign the corresponding fields in `struct rsa_key`. Top-level entry points are `rsa_parse_pub_key()` and `rsa_parse_priv_key()`, which dispatch into the generated ASN.1 BER decoders from `rsapubkey.asn1.h` and `rsaprivkey.asn1.h`.

## Control flow
A caller initializes an empty `struct rsa_key` and passes the encoded blob to one of the parse functions. The generated BER decoder walks the ASN.1 structure and calls back into the relevant `rsa_get_*` functions as each component is encountered. Those callbacks enforce basic presence and size checks, apply the FIPS minimum-modulus-length rule in `rsa_get_n()`, and leave the structure populated with borrowed pointers into the original key buffer.

## Dependencies
Depends on the internal RSA key structure definition, FIPS policy state, and generated ASN.1 decoders. Because the helper stores raw pointers rather than copying data, the caller must keep the original key buffer alive long enough for subsequent MPI conversion or processing.

## Integration points
The raw RSA engine in `rsa.c` depends on these helpers to interpret BER-encoded key blobs accepted through the Crypto API. Any other RSA consumer in the kernel that wants parsed components in `struct rsa_key` form can reuse these exported entry points.

## Risks
Borrowed-pointer parsing is efficient but shifts lifetime responsibility to callers. The helper performs only structural and basic size validation; deeper semantic checks, such as whether CRT factors are mathematically consistent, are left to later stages. FIPS-specific modulus checks are concentrated in `rsa_get_n()`, so any bypass around this helper would need to replicate those rules.

## Test/build signals
Successful build requires the generated ASN.1 decoders and `struct rsa_key` definitions to stay in sync. Runtime signals include successful parsing of known-good BER keys, expected rejection of malformed sequences or undersized FIPS keys, and correct downstream MPI conversion by the RSA core.
