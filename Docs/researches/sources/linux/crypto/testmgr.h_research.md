# Research: sources/linux/crypto/testmgr.h

Synthesized from oversized-file chunk research.

## Chunk Map
- chunk_e9c41c0b6fda_0001: lines 1-5625
- chunk_0cba5e8404a3_0002: lines 5626-12675
- chunk_bd01581dc610_0003: lines 12676-19878
- chunk_a03574bcf165_0004: lines 19879-27109
- chunk_1d81dab18f82_0005: lines 27110-33819
- chunk_9032c73bd08a_0006: lines 33820-38163

## Synthesized Findings

### chunk_e9c41c0b6fda_0001 lines 1-5625

# Chunk Research: chunk_e9c41c0b6fda_0001

Source path: `sources/linux/crypto/testmgr.h`
Line range: 1-5625

## Scope And Purpose

This chunk is the opening portion of Linux's crypto test-manager vector header. It defines the shared test-vector data contracts used by `crypto/testmgr.c`, then supplies static vectors for asymmetric crypto, key-agreement protocols, and the first hash/digest algorithms. There is no runtime function implementation here; the "control flow" is data-driven through arrays of typed records and through preprocessor branches that change which bytes are compiled.

The chunk begins the include guard `_CRYPTO_TESTMGR_H`, includes `linux/oid_registry.h` and `crypto/internal/ecc.h`, defines `MAX_IVLEN`, and declares the common vector structs:

- `struct hash_testvec`: hash/HMAC message, optional key, expected digest, sizes, expected setkey/digest errors, and FIPS skip flag.
- `struct cipher_testvec`: symmetric cipher key, IVs, plaintext/ciphertext, weak-key flag, sizes, FIPS skip, and expected errors.
- `struct aead_testvec`: AEAD key, IV, plaintext, associated data, authenticated ciphertext, auth failure flag, weak-key flag, sizes, and expected errors.
- `struct drbg_testvec`: entropy, prediction-resistance entropy, additional data, personalization string, and expected DRBG output.
- `struct akcipher_testvec`: asymmetric cipher key/message/ciphertext sizes and public-key-vector flag.
- `struct sig_testvec`: signature key, optional parameters, message, signature, sizes, public-key-vector flag, and `enum OID` algorithm id.
- `struct kpp_testvec`: key-agreement secrets, peer public key, expected generated public key, expected shared secret, sizes, and `genkey` flag.

## APIs And Data Exports

The visible exports in this chunk are header-local `static const` templates, intended to be included by the crypto test manager rather than linked as external symbols. The primary arrays covered are:

- `rsa_tv_template`: RSA akcipher vectors with DER-encoded private/public keys, messages, ciphertexts, explicit byte sizes, and one public-key-only verification/decrypt vector.
- `ecdsa_nist_p192_tv_template`, `ecdsa_nist_p256_tv_template`, `ecdsa_nist_p384_tv_template`, `ecdsa_nist_p521_tv_template`: raw ECDSA public-key signature vectors for NIST curves using SHA-family message digests.
- `x962_ecdsa_nist_p192_tv_template`, `x962_ecdsa_nist_p256_tv_template`, `x962_ecdsa_nist_p384_tv_template`, `x962_ecdsa_nist_p521_tv_template`: the same conceptual ECDSA tests with X9.62/DER encoded signatures.
- `p1363_ecdsa_nist_p256_tv_template`: one P1363 fixed-width ECDSA signature vector.
- `ecrdsa_tv_template`: EC-RDSA vectors with GOST parameter encodings and OID selectors.
- `pkcs1_rsa_none_tv_template` and `pkcs1_rsa_tv_template`: RSA signature vectors for PKCS#1, including the "none" hash variant and a CAVS SHA-256 case.
- `dh_tv_template`: finite-field DH vectors carrying explicit p/g/key parameters inside encoded secrets.
- `ffdhe2048_dh_tv_template`, `ffdhe3072_dh_tv_template`, `ffdhe4096_dh_tv_template`, `ffdhe6144_dh_tv_template`, `ffdhe8192_dh_tv_template`: RFC-style fixed-group DH vectors, marked `__maybe_unused`.
- `ecdh_p192_tv_template`, `ecdh_p256_tv_template`, `ecdh_p384_tv_template`: ECDH vectors for NIST curves.
- Hash vectors starting at `md4_tv_template` and continuing through `sha384_tv_template` in this chunk: MD4, SHA3-224/256/384/512, MD5, RIPEMD-160, Streebog-256/512, HMAC-Streebog-256/512, SM3, HMAC-SM3, SHA-1, SHA-224, SHA-256, and the beginning of SHA-384.

The helper macro `be64_to_cpua()` is defined differently under `CONFIG_CPU_BIG_ENDIAN` and little-endian builds. It is used by the raw ECDSA vectors to initialize compound-literal byte arrays in the word order expected by the ECC implementation. The vector sizes use `ECC_MAX_BYTES` from `crypto/internal/ecc.h`, and the EC-RDSA vectors use OID values from `linux/oid_registry.h`.

## Control Flow

There is no executable branch logic beyond preprocessing. Test execution is delegated to downstream consumers that iterate the arrays and interpret each struct field.

Visible compile-time branches are significant:

- `#ifndef CONFIG_CRYPTO_FIPS` excludes selected RSA akcipher vectors from FIPS builds. The excluded cases include shorter RSA key sizes or cases that are not suitable for FIPS-mode execution.
- `#ifdef CONFIG_CPU_BIG_ENDIAN` changes byte order emitted by `be64_to_cpua()` so raw ECDSA signatures are laid out correctly for the target architecture.
- Many KPP secret blobs use `#ifdef __LITTLE_ENDIAN` to encode internal length/type fields in native endian form for DH and ECDH parser inputs.
- FFDHE vectors are annotated `__maybe_unused`, indicating their inclusion depends on build/test selection and avoiding compiler warnings when unused.
- `public_key_vec = true` marks signature and RSA vectors that should be exercised with public-key semantics. `genkey = true` marks key-agreement vectors where the tested implementation should generate the local private/public material rather than consuming a fully specified local secret.

The data flow for a downstream test is straightforward: select the algorithm's template, set keys/parameters from the vector, run the relevant crypto operation, then compare output/error status to the vector's expected values and size fields.

## State And Invariants

The only state is immutable compile-time data. Key invariants visible in this chunk:

- Size fields must match the adjacent byte strings exactly; the test manager relies on explicit sizes because many vectors contain NUL bytes.
- Empty plaintext test cases generally omit `psize` or set it to zero; nonempty strings must supply exact byte lengths.
- Signature vectors distinguish raw fixed-width signatures from X9.62 DER signatures and P1363 signatures by array name and `c_size`; consumers must not infer the encoding solely from `struct sig_testvec`.
- KPP `secret_size`, `b_secret_size`, `b_public_size`, `expected_a_public_size`, and `expected_ss_size` define binary contracts for parsers and comparison buffers.
- `genkey` KPP cases commonly provide a minimal local `secret` header and a full `b_secret`/`b_public`, so the expected public key/shared secret may be produced through generated local state.
- `zeroed_string[48]` is declared but not used in this chunk; it is likely referenced by later vectors in this file.

## Dependencies

This chunk depends on kernel crypto test-manager conventions and several external definitions:

- `bool`, fixed integer aliases, and kernel error-code conventions are expected from the including kernel environment.
- `enum OID` and GOST OID constants such as `OID_gost2012PKey256` and `OID_gost2012PKey512` come from `linux/oid_registry.h`.
- `ECC_MAX_BYTES` comes from `crypto/internal/ecc.h` and controls the raw ECDSA signature buffer size.
- `CONFIG_CRYPTO_FIPS`, `CONFIG_CPU_BIG_ENDIAN`, and `__LITTLE_ENDIAN` are build configuration or compiler-endian macros.
- `__maybe_unused` is a kernel annotation used on large FFDHE tables.

The comments identify provenance for some vectors: RSA encryption vectors are borrowed from OpenSSL; PKCS#1 RSA-none vectors cite external .NET/RSA examples; PKCS#1 RSA signature vectors cite CAVS; MD4 and SHA-family sections cite RFC/FIPS/NIST sources.

## Risks And Edge Cases

- The file is extremely data dense; a one-byte or one-size typo silently changes a test oracle. Manual edits to byte strings are high risk.
- Endian-dependent KPP secret headers and `be64_to_cpua()` make behavior architecture-sensitive. Any consumer assuming network byte order for all fields would misread these vectors.
- FIPS gating means vector coverage differs by build. A failure to preserve `CONFIG_CRYPTO_FIPS` guards can add non-FIPS-approved vectors to FIPS runs or remove intended non-FIPS coverage.
- Raw ECDSA signatures are padded to `ECC_MAX_BYTES * 2`; this couples vector layout to kernel ECC maximum sizing rather than only the curve size.
- Some public-key-only vectors intentionally omit private key material. Consumers must honor `public_key_vec` instead of assuming every key blob is private.
- The large FFDHE8192 vectors create significant object size and compile-time cost; the `__maybe_unused` annotation reduces warning noise but not storage if included.
- The chunk terminates mid-array inside `sha384_tv_template`; any per-file synthesis must merge with the next chunk before claiming complete SHA-384 coverage.

## Unresolved Cross-Chunk References

- The include guard closes only at the end of `testmgr.h`, outside this chunk.
- `sha384_tv_template` starts at line 5551 but is incomplete at line 5625; its long 1023-byte plaintext vector, digest, closing braces, and later SHA-512/hash/HMAC/cipher/AEAD/DRBG/compression templates continue in later chunks.
- `zeroed_string[48]` is declared in this chunk but not consumed here.
- The actual mapping from algorithm names to these template arrays is not in this header chunk; it is expected in `crypto/testmgr.c` or later portions of the test-manager codebase.
- The struct fields for cipher, AEAD, and DRBG are defined here, but most corresponding vector arrays occur after this chunk.


### chunk_0cba5e8404a3_0002 lines 5626-12675

# Chunk Research: chunk_0cba5e8404a3_0002

Source path: `sources/linux/crypto/testmgr.h`
Line range: 5626-12675

## Scope

This chunk is a data-only region of the Linux crypto test manager header. It contains static test-vector arrays used by `crypto/testmgr.c` self-test routines. The chunk begins in the middle of the final SHA-384 vector's long plaintext literal, closes `sha384_tv_template`, defines many complete hash and cipher vector arrays, then ends in the middle of `sm4_gcm_tv_template`.

The visible exported API surface is a set of `static const` arrays whose names are later referenced from `alg_test_descs` through `__VECS(...)` or `____VECS(...)` initializers. There are no functions, macros, loops, or local executable control-flow constructs in this chunk.

## APIs And Data Contracts

The chunk uses three test-vector structures defined earlier in the file:

- `struct hash_testvec`: fields visible here include `key`, `ksize`, `plaintext`, `psize`, `digest`, and `fips_skip`.
- `struct cipher_testvec`: fields visible here include `key`, `klen`, `iv`, `iv_out`, `ptext`, `ctext`, `len`, `wk`, and `setkey_error`.
- `struct aead_testvec`: fields visible here include `key`, `klen`, `iv`, `ptext`, `plen`, `assoc`, `alen`, `ctext`, and `clen`.

Hash-vector arrays in this chunk:

- `sha512_tv_template` for SHA-512 NIST/kerneli vectors.
- `wp512_tv_template`, `wp384_tv_template`, and `wp256_tv_template` for Whirlpool-family output lengths.
- HMAC vectors: `hmac_md5_tv_template`, `hmac_rmd160_tv_template`, `hmac_sha1_tv_template`, `hmac_sha224_tv_template`, `hmac_sha256_tv_template`, `hmac_sha384_tv_template`, `hmac_sha512_tv_template`, `hmac_sha3_224_tv_template`, `hmac_sha3_256_tv_template`, `hmac_sha3_384_tv_template`, and `hmac_sha3_512_tv_template`.
- MAC vectors: `aes_cmac128_tv_template`, `aes_cbcmac_tv_template`, `des3_ede_cmac64_tv_template`, and `aes_xcbc128_tv_template`.

Cipher-vector arrays in this chunk:

- DES family: `des_tv_template`, `des_cbc_tv_template`, `des_ctr_tv_template`, `des3_ede_tv_template`, `des3_ede_cbc_tv_template`, and `des3_ede_ctr_tv_template`.
- Blowfish family: `bf_tv_template`, `bf_cbc_tv_template`, and `bf_ctr_tv_template`.
- Twofish family: `tf_tv_template`, `tf_cbc_tv_template`, `tf_ctr_tv_template`, `tf_lrw_tv_template`, and `tf_xts_tv_template`.
- Serpent family: `serpent_tv_template`, `serpent_cbc_tv_template`, `serpent_ctr_tv_template`, `serpent_lrw_tv_template`, and `serpent_xts_tv_template`.
- SM4 family: `sm4_tv_template`, `sm4_cbc_tv_template`, `sm4_ctr_tv_template`, `sm4_ctr_rfc3686_tv_template`, `sm4_cts_tv_template`, and `sm4_xts_tv_template`.

AEAD-vector content begins with `sm4_gcm_tv_template`. The chunk includes the RFC 8998 Appendix A.1 SM4-GCM case, two zero-key cases derived from AES-GCM vectors using `zeroed_string`, and several explicit key/IV/plaintext/AAD/ciphertext/tag cases. The array continues beyond this chunk.

## Control Flow

The only control flow involving this chunk occurs in `testmgr.c`, outside the header. `alg_test()` locates an `alg_test_descs` entry by algorithm name, then dispatches to hash, skcipher, cipher, or AEAD test helpers. Descriptor entries bind many arrays from this chunk to algorithms, for example `sha512`, `wp512`, `xcbc(aes)`, `hmac(sha256)`, `hmac(sha3-512)`, `ecb(des)`, `ctr(des3_ede)`, `xts(twofish)`, `xts(serpent)`, `xts(sm4)`, and `gcm(sm4)`.

For hash arrays, `alg_test_hash()` and `__alg_test_hash()` iterate over `struct hash_testvec` entries, skip entries marked `fips_skip` when FIPS mode is enabled, and run both ahash and shash paths where available. The HMAC and MAC arrays depend on the harness setting keys before digesting keyed vectors.

For `struct cipher_testvec` arrays, `test_cipher()` and `test_skcipher_vec_cfg()` set the key, optionally set `CRYPTO_TFM_REQ_FORBID_WEAK_KEYS` when `wk` is true, encrypt or decrypt using `ptext`/`ctext`, compare the full `len`, and validate `iv_out` for modes that mutate IV/counter state. Vectors with `setkey_error = -EINVAL` are expected to fail key setup rather than run encryption.

For `sm4_gcm_tv_template`, `test_aead_vec_cfg()` computes `authsize` as `clen - plen`, sets the key, calls `crypto_aead_setauthsize()`, builds scatterlists from AAD plus plaintext or ciphertext, and verifies encryption/decryption. A missing `iv` is interpreted by the harness as an all-zero IV.

## State And Dependencies

The arrays are immutable `static const` file-scope data. Runtime state lives in the test harness: allocated transforms, requests, scatterlists, IV scratch buffers, request flags, and FIPS mode. This chunk contributes expected bytes and metadata only.

Important dependencies visible or implied in this chunk:

- Earlier declarations of `struct hash_testvec`, `struct cipher_testvec`, `struct aead_testvec`, `MAX_IVLEN`, and `zeroed_string`.
- Linux error code `-EINVAL` used by weak DES-key vectors.
- `CRYPTO_TFM_REQ_FORBID_WEAK_KEYS`, triggered through the `wk` field in DES weak-key cases.
- Algorithm descriptor mappings in `sources/linux/crypto/testmgr.c`; unused arrays would compile but would not be exercised unless a descriptor references them.
- Generic-driver comparison paths in `testmgr.c` for several algorithms, such as SHA-512, SHA-3 HMAC variants, CMAC/XCBC, and XTS modes.

## Risks

- Boundary risk: the chunk starts inside a string literal for `sha384_tv_template` and ends inside `sm4_gcm_tv_template`; a merged per-file report must combine adjacent chunks to understand those full arrays.
- Length-field correctness is critical. `psize`, `ksize`, `len`, `plen`, `alen`, and `clen` must match the byte-string literals or harness comparison and scatterlist setup can fail or read the wrong expected span.
- AEAD `clen - plen` is treated as authentication tag length. Incorrect values in SM4-GCM vectors would test the wrong tag size.
- `iv_out` values for CBC/CTR vectors are behavioral assertions about IV mutation. They are easy to break when altering vector lengths or mode semantics.
- Weak-key DES vectors intentionally expect `setkey_error = -EINVAL`; removing `wk` or changing expected errors would turn negative tests into false failures.
- `fips_skip` appears on selected HMAC vectors with non-approved or special-case inputs. Its meaning depends on global `fips_enabled` logic in `testmgr.c`.
- Several vectors use `zeroed_string`, which is a fixed-size zero buffer declared earlier. Any vector referencing it must keep requested lengths within that buffer's capacity.

## Unresolved Cross-Chunk References

- Lines before 5626 contain the start of the SHA-384 test vector whose plaintext, `psize`, and digest are closed at 5626-5736.
- Lines after 12675 contain the remainder of `sm4_gcm_tv_template`, including more SM4-GCM cases and the array terminator.
- The descriptor table in `sources/linux/crypto/testmgr.c` determines which arrays in this chunk are live for particular algorithm names.
- Later chunks of `testmgr.h` provide additional SM4 AEAD/MAC arrays and many other algorithm vectors that share the same struct contracts and harness paths.


### chunk_bd01581dc610_0003 lines 12676-19878

# Chunk Research: chunk_bd01581dc610_0003

Source: `sources/linux/crypto/testmgr.h`
Line range: 12676-19878

## Scope

This chunk is a data-only region of Linux crypto self-test vectors. It starts in the tail of `sm4_gcm_tv_template[]`, then defines complete SM4 CCM/hash-MAC vectors, CAST6 block/mode vectors, many AES and authenc AEAD vectors, AES LRW/XTS/CTR vectors, and ends inside `aes_ctr_rfc3686_tv_template[]`.

No executable functions, macros, or dispatch tables are defined in this chunk. Its API surface is the set of `static const` arrays consumed elsewhere in `testmgr.h`/`testmgr.c` through `struct aead_testvec`, `struct hash_testvec`, and `struct cipher_testvec`.

## APIs and Data Exports

- `sm4_ccm_tv_template[]` at 12867-13176: `struct aead_testvec` entries for SM4-CCM, including RFC 8998 Appendix A.2 and generated AES-CCM-derived cases. Uses `.key`, `.klen`, `.iv`, `.ptext`, `.assoc`, `.alen`, `.ctext`, `.plen`, and `.clen`.
- `sm4_cbcmac_tv_template[]`, `sm4_cmac128_tv_template[]`, and `sm4_xcbc128_tv_template[]` at 13177-13319: `struct hash_testvec` keyed MAC vectors using `.key`, `.plaintext`, `.digest`, `.psize`, and `.ksize`.
- `cast6_tv_template[]`, `cast6_cbc_tv_template[]`, `cast6_ctr_tv_template[]`, `cast6_lrw_tv_template[]`, and `cast6_xts_tv_template[]` at 13320-14069: `struct cipher_testvec` entries for CAST6 raw block, CBC, CTR, LRW, and XTS modes. Several cases use `.iv_out` to validate final IV/counter state.
- `aes_tv_template[]`, `aes_cbc_tv_template[]`, `aes_lrw_tv_template[]`, `aes_xts_tv_template[]`, `aes_ctr_tv_template[]`, and the first part of `aes_ctr_rfc3686_tv_template[]` at 14070-19878: AES cipher vectors covering ECB-like single-block AES, CBC, LRW, XTS, CTR, and RFC3686 CTR with nonce appended to key material.
- Authenc AEAD vectors at 14456-18489: `hmac_{md5,sha1,sha224,sha256,sha384,sha512}_aes_cbc_tv_temp[]`, matching AES-CTR-RFC3686 variants for MD5/SHA1/SHA224/SHA256/SHA384/SHA512, null-cipher templates, DES-CBC templates, and DES3-EDE-CBC templates. These are `struct aead_testvec` definitions for authenc-style combined authentication/encryption algorithms.

Approximate complete arrays defined in this chunk are: one SM4-CCM AEAD array, three SM4 keyed hash/MAC arrays, five CAST6 cipher arrays, five AES cipher arrays before LRW/XTS/CTR, twenty-six authenc AEAD arrays, AES-LRW, AES-XTS, AES-CTR, and the beginning of AES-CTR-RFC3686. The exact test count is fixed by C initializers rather than separate count constants in this chunk.

## Control Flow

There is no local branching or runtime control flow. Control flow is implicit:

1. The crypto test manager chooses an algorithm entry from mapping tables outside this chunk.
2. That entry points at one of these static arrays and a test count.
3. Generic cipher, hash, or AEAD test routines allocate a transform, call setkey/setauthsize as needed, run encrypt/decrypt or digest operations, and compare output against `.ctext`, `.ptext`, `.digest`, `.iv_out`, and length fields.
4. For authenc vectors, the key bytes encode `struct rtattr`-style authentication and encryption key attributes. Comments mark fields such as RTA length, type, and encryption key length; consumers rely on authenc setkey parsing outside this chunk.

The main behavior encoded by this chunk is therefore declarative: lengths, expected output bytes, final IV/counter bytes, skipped-in-FIPS flags, and source-vector provenance comments determine how external test loops behave.

## State and Invariants

- All arrays are `static const`; they are immutable file-local state.
- Length fields are authoritative. For AEAD vectors, `.plen`, `.alen`, and `.clen` must match the string literal byte counts, with `.ctext` representing ciphertext concatenated with authentication tag. Authenc `.clen` values commonly use expressions such as `64 + 32` to encode plaintext length plus digest/tag length.
- For keyed hashes, `.psize` and `.ksize` define how much of `.plaintext` and `.key` is consumed.
- For cipher vectors, `.len` defines both plaintext and ciphertext size. `.iv_out` is present where the external cipher test harness checks post-operation IV or counter state.
- `zeroed_string` is referenced by earlier/later vectors visible at the boundary and is defined elsewhere in the file.
- `aes_xts_tv_template[]` has one `.fips_skip = 1` vector at line 18761 for the all-zero XTS-AES key case, so FIPS mode should skip that known-disallowed test.
- No `.novrfy`, `.wk`, `.setkey_error`, `.setauthsize_error`, `.crypt_error`, or hash error expectations are present in the requested range. The visible vectors are success-path tests except for the FIPS skip marker.

## Dependencies

- Type definitions for `struct aead_testvec`, `struct hash_testvec`, and `struct cipher_testvec` appear earlier in `testmgr.h`.
- The arrays depend on Linux crypto implementations and mode templates for SM4, CAST6, AES, HMAC, CMAC, CBC-MAC, XCBC, CCM, CBC, CTR, LRW, XTS, RFC3686 CTR, DES, DES3-EDE, `ecb(cipher_null)`, and authenc composition.
- External mapping tables outside this chunk must reference the correct array symbol and vector count. Renaming or moving an array without updating those tables would silently break algorithm coverage or build references.
- Authenc vectors depend on the kernel authenc key format; the embedded RTA-style key encoding is not self-describing to the C type system and must remain byte-accurate.
- Several vectors are imported from RFCs, NIST SP800-38A, IEEE P1619 documents, Crypto++, and generated transformations. The comments are provenance only; the test harness does not validate provenance.

## Notable Data Groups

- SM4 coverage includes the tail of SM4-GCM from the previous chunk, complete SM4-CCM vectors, and SM4 CBC-MAC/CMAC/XCBC keyed hash vectors.
- CAST6 coverage includes RFC 2612 block vectors and generated mode vectors for CBC, CTR, LRW, and XTS with long 512-byte examples.
- AES basic coverage includes FIPS-197 single-block keys of 128/192/256 bits and Crypto++ generated long-block vectors.
- AES-CBC coverage includes RFC 3602, NIST SP800-38A AES-192/AES-256, generated Crypto++ cases, and `.iv_out` verification.
- Authenc coverage repeats a structured matrix: HMAC digest family times AES-CBC or AES-CTR-RFC3686, plus null cipher, DES-CBC, and DES3-EDE-CBC variants. These validate authentication tag lengths of MD5/SHA1/SHA224/SHA256/SHA384/SHA512 and encryption key sizes of AES-128/192/256, DES, and 3DES.
- AES storage-mode coverage includes LRW vectors from IEEE P1619 discussions and XTS-AES vectors, including long 512-byte data units and a FIPS-skipped all-zero key case.
- CTR coverage includes NIST SP800-38A Appendix F.5, Crypto++ counter wrap/final-counter cases, and RFC3686 key+nonce layouts. The requested chunk ends before the final RFC3686 array initializer closes.

## Risks

- Boundary risk: line 12676 is in the middle of `sm4_gcm_tv_template[]`; the opening symbol, earlier SM4-GCM vectors, and maybe count references are in the previous chunk. A merger must not treat the initial bytes as a standalone declaration.
- Boundary risk: line 19878 is in the middle of a large generated `aes_ctr_rfc3686_tv_template[]` entry. The remaining plaintext/ciphertext bytes, `.len`, closing braces, and following arrays are in the next chunk.
- Literal length drift is the highest maintenance risk. C string literals with embedded NUL bytes do not protect against a mismatched `.plen`, `.clen`, `.len`, `.psize`, or `.ksize`; mistakes surface only as runtime self-test failures.
- Authenc key encoding is fragile because RTA length/type and encryption-key length comments must match the byte stream. A byte-order or length mistake can make setkey fail before cryptographic comparison.
- `.iv_out` expectations encode mode-specific state transitions. Different implementations must match the test manager's expected counter/IV update semantics, not only the ciphertext.
- Some vectors use very long string literals. Merge conflicts or line edits can easily remove, duplicate, or reorder bytes without compiler diagnostics.
- The FIPS skip flag on the all-zero XTS vector is semantically important; losing it would create false failures or policy violations under FIPS-mode test runs.

## Unresolved Cross-Chunk References

- Previous chunk: owns the start of `sm4_gcm_tv_template[]` and the context for the partial SM4-GCM vector that continues through lines 12676-12865.
- Previous chunk or file header: owns definitions of `zeroed_string` and the test vector struct declarations referenced here.
- Later chunk: owns the rest and closure of `aes_ctr_rfc3686_tv_template[]`, including the remaining generated Crypto++ vector body after line 19878.
- Later or earlier table chunks: own algorithm-to-template mappings and vector counts that reference these symbols. This chunk alone does not show which exact `alg_test_desc` entries consume each array.
- Test execution logic in `testmgr.c` or other portions of `testmgr.h` determines how `.fips_skip`, `.iv_out`, authenc keys, and AEAD tag lengths are interpreted.


### chunk_a03574bcf165_0004 lines 19879-27109

# Chunk Research: chunk_a03574bcf165_0004

Source path: `sources/linux/crypto/testmgr.h`  
Line range: 19879-27109

## Scope

This chunk is a data-only section of the Linux crypto test manager header. It contains static test-vector arrays consumed by `crypto/testmgr.c` and related algorithm lookup tables elsewhere in `testmgr.h`. There are no executable functions or local control structures in this range; behavior is driven by how the generic test manager iterates these `static const` arrays and interprets their struct fields.

The chunk starts in the middle of `aes_ctr_rfc3686_tv_template[]` and ends in the middle of `aria_cbc_tv_template[]`, so both endpoints depend on adjacent chunks for complete array definitions.

## APIs And Data Structures

Visible arrays use four shared test-vector APIs:

- `struct aead_testvec`: AEAD inputs and expected outputs through `.key`, `.klen`, `.iv`, `.assoc`, `.alen`, `.ptext`, `.plen`, `.ctext`, `.clen`, and negative-authentication flag `.novrfy`.
- `struct drbg_testvec`: deterministic random bit generator inputs through `.entropy`, prediction-resistance entropy `.entpra`/`.entprb`, expected output `.expected`, additional input `.addtla`/`.addtlb`, personalization `.pers`, and corresponding length fields.
- `struct cipher_testvec`: block/stream cipher vectors through `.key`, `.klen`, `.iv`, `.iv_out`, `.ptext`, `.ctext`, and `.len`.
- `struct hash_testvec`: keyed MAC/hash vectors through `.key`, `.plaintext`, `.digest`, `.psize`, and `.ksize`.

The named templates fully or partially visible in this range are:

- Tail of `aes_ctr_rfc3686_tv_template[]` from the previous chunk.
- `aes_gcm_tv_template[]`.
- `aes_gcm_rfc4106_tv_template[]`.
- `aes_gcm_rfc4543_tv_template[]`.
- `aes_ccm_tv_template[]`.
- `aes_ccm_rfc4309_tv_template[]`.
- `rfc7539_tv_template[]`.
- `rfc7539esp_tv_template[]`.
- `aegis128_tv_template[]`.
- `drbg_pr_sha256_tv_template[]`.
- `drbg_pr_hmac_sha256_tv_template[]`.
- `drbg_pr_ctr_aes128_tv_template[]`.
- `drbg_nopr_sha256_tv_template[]`.
- `drbg_nopr_hmac_sha256_tv_template[]`.
- `drbg_nopr_hmac_sha512_tv_template[]`.
- `drbg_nopr_ctr_aes192_tv_template[]`.
- `drbg_nopr_ctr_aes256_tv_template[]`.
- `drbg_nopr_ctr_aes128_tv_template[]`.
- `cast5_tv_template[]`, `cast5_cbc_tv_template[]`, and `cast5_ctr_tv_template[]`.
- `arc4_tv_template[]`.
- `tea_tv_template[]`, `xtea_tv_template[]`, and `xeta_tv_template[]`.
- `khazad_tv_template[]`.
- `anubis_tv_template[]` and `anubis_cbc_tv_template[]`.
- `fcrypt_pcbc_tv_template[]`.
- `camellia_cmac128_tv_template[]`.
- `camellia_tv_template[]`, `camellia_cbc_tv_template[]`, `camellia_ctr_tv_template[]`, `camellia_lrw_tv_template[]`, and `camellia_xts_tv_template[]`.
- `seed_tv_template[]`.
- `aria_tv_template[]`.
- Start of `aria_cbc_tv_template[]`, continuing into the next chunk.

## Control Flow

There is no direct control flow in this chunk. The observable control path is external:

1. The test manager maps an algorithm name and mode to one of these template arrays.
2. It allocates the appropriate transform type, sets `.key` with `.klen`, applies `.iv` when the mode needs one, and feeds plaintext, ciphertext, associated data, or DRBG material from each vector.
3. It compares produced bytes against `.ctext`, `.ptext`, `.digest`, or `.expected` depending on transform type.
4. For AEAD vectors with `.novrfy = 1`, decrypt/verify is expected to fail rather than produce authenticated plaintext.
5. For stateful cipher modes, `.iv_out` verifies that the implementation updates the IV/counter to the expected post-operation value.

The ordering inside each array is therefore semantically important: each initializer is one test case, and the containing array bounds determine how many cases external code executes.

## State

All state visible here is immutable compile-time fixture data:

- Keys cover multiple legal key sizes, including AES/Camellia 128/192/256-bit forms, AEAD-with-salt key lengths for RFC4106/RFC4309/RFC7539 ESP variants, CAST5 variable-length keys, and Camellia LRW/XTS combined key material.
- IVs/nonces cover all-zero values, standards-derived values, packet-style ESP nonces, and counter boundary cases.
- Associated data covers AEAD authentication-only inputs, ESP header-like inputs, empty associated data, and non-block-aligned lengths.
- Length fields are part of the test contract. Several vectors use zero-length plaintext, zero-length associated data, partial-block plaintext, long 496/512/1008/1011-byte cipher payloads, and authentication-tag-only ciphertext.
- DRBG vectors model internal generation state indirectly through entropy, reseed/prediction-resistance entropy, personalization strings, additional inputs, and expected output lengths.

No mutable global variables are defined in this range.

## Dependencies

This chunk depends on definitions outside the range:

- Struct declarations for `aead_testvec`, `drbg_testvec`, `cipher_testvec`, and `hash_testvec` appear earlier in `testmgr.h`.
- Shared fixture constants such as `zeroed_string` are defined outside this chunk.
- Algorithm-to-template binding is elsewhere in `testmgr.h` or `testmgr.c`; these static arrays are not self-registering.
- The test execution semantics for `.novrfy`, `.iv_out`, `.alen`, `.clen`, `.expectedlen`, and DRBG fields are implemented outside this header.

It also references external vector sources in comments: McGrew/Viega GCM material, RFC3610, RFC4106/4309/4543-style ESP cases, RFC7539 ChaCha20-Poly1305, NIST SP800-90A DRBG CAVP/ACVP material, RFC2144 CAST5, OpenSSL ARC4 vectors, Crypto++ generated vectors, SUPERCOP AEGIS-128 output, Arla/OpenAFS FCrypt material, and Camellia CMAC draft vectors.

## Risks And Edge Cases

- The chunk starts mid-initializer for `aes_ctr_rfc3686_tv_template[]`. Reviewing this chunk alone cannot validate that the preceding `.key`, `.iv`, `.ptext`, and array opener are intact.
- The chunk ends mid-array in `aria_cbc_tv_template[]`. The visible ARIA-CBC vectors are only the beginning of that template, and the array close is outside this chunk.
- Byte-string length fields are high-risk maintenance points. A mismatch between `.plen`, `.clen`, `.len`, `.alen`, or `.expectedlen` and the literal byte count can produce false failures or missed coverage.
- AEAD negative tests rely on `.novrfy = 1`. Accidentally removing or moving these flags would invert expected behavior for authentication-failure vectors.
- Stateful cipher vectors with `.iv_out` are sensitive to mode-specific post-operation state. These are especially relevant for CBC/CTR tests, including counter wrap and partial-block cases.
- DRBG vectors cast string literals to `unsigned char *`; they are fixture inputs, but the cast hides constness and relies on consumers not mutating them.
- Several algorithms in this range are legacy or niche (`ARC4`, `TEA`, `XTEA`, `XETA`, `Khazad`, `Anubis`, `FCrypt`). Their presence is test coverage, not a recommendation of cryptographic strength.
- Large generated vectors create merge-conflict and transcription risk. The compiler will accept many malformed byte-string changes unless length fields or expected outputs expose them during tests.

## Unresolved Cross-Chunk References

- `aes_ctr_rfc3686_tv_template[]` begins before line 19879 and must be merged with the previous chunk to understand the complete AES CTR RFC3686 test set.
- `aria_cbc_tv_template[]` continues after line 27109 and must be merged with the next chunk to know all ARIA-CBC cases and the final array boundary.
- The relation between these arrays and algorithm names in the test manager table is outside this chunk.
- Struct field comments and exact semantics for special fields such as `.novrfy`, `.iv_out`, and DRBG prediction-resistance fields are outside this chunk.



### chunk_1d81dab18f82_0005 lines 27110-33819

# Chunk Research: chunk_1d81dab18f82_0005

Source path: `sources/linux/crypto/testmgr.h`
Line range: 27110-33819

## Scope

This chunk covers a data-only section of Linux's crypto test manager header. It starts inside `aria_cbc_tv_template[]`, continues through complete ARIA CTR and ARIA GCM templates, ChaCha20/XChaCha stream-cipher templates, XChaCha12 templates, and Adiantum templates, then ends inside a long `adiantum_xchacha20_aes_tv_template[]` ciphertext literal.

The chunk contains no executable functions, macros, or control statements. Its API surface is the set of `static const` test-vector arrays consumed by the crypto test manager: `struct cipher_testvec` arrays for cipher/skcipher algorithms and one `struct aead_testvec` array for ARIA-GCM.

## APIs And Data Contracts

- `aria_cbc_tv_template[]` is already open when the chunk begins. Visible entries provide ARIA-CBC vectors with 16-byte IVs, `key` sizes of 16, 24, and 32 bytes, plaintext/ciphertext buffers, and `.len` values stepping by 16 bytes from the partial 48-byte entry through 160-byte entries.
- `aria_ctr_tv_template[]` is complete in this chunk. It follows the same `struct cipher_testvec` shape but represents ARIA in CTR mode, with 16-byte IV/counter inputs and key lengths of 16, 24, and 32 bytes. Each key-size group has vector lengths from 16 to 160 bytes in 16-byte increments.
- `aria_gcm_tv_template[]` is complete in this chunk and uses `struct aead_testvec`. It has two ARIA-GCM authenticated-encryption vectors: one 128-bit key and one 256-bit key. Both include a 12-byte IV, 12 bytes of associated data, 160-byte plaintext, and 176-byte ciphertext+authentication tag output.
- `chacha20_tv_template[]` is complete in this chunk. It includes RFC7539 Appendix A.2 vectors and one self-made long-data vector. The visible lengths are 64, 375, 127, and 1281 bytes with 32-byte keys and 16-byte IV/counter inputs in the Linux test-vector format.
- `xchacha20_tv_template[]` is complete in this chunk. It includes short zero/plaintext vectors, vectors mirroring the ChaCha20 test material under XChaCha20 nonces, and an IETF draft XChaCha test vector. Visible lengths include 29, 91, 64, 375, 127, 1281, and 304 bytes.
- `xchacha12_tv_template[]` is complete in this chunk. Comments state it reuses the XChaCha20 plaintext/nonce material but recomputes ciphertext with XChaCha12 using modified libsodium. It has the same visible length set as XChaCha20: 29, 91, 64, 375, 127, 1281, and 304 bytes.
- `adiantum_xchacha12_aes_tv_template[]` is complete in this chunk. It contains Adiantum vectors from Google's Adiantum repository with 32-byte keys, 32-byte IV/tweak values, and lengths 16, 31, 128, 512, 1536, and 4096 bytes.
- `adiantum_xchacha20_aes_tv_template[]` begins in this chunk. The visible complete entries cover lengths 16, 31, 128, 512, and 1536 bytes, then the chunk continues into the 4096-byte vector and stops mid-`.ctext` string at line 33819.

For `struct cipher_testvec`, the recurring fields are `.key`, `.klen`, `.iv`, `.ptext`, `.ctext`, and `.len`. For `struct aead_testvec`, the relevant fields are `.key`, `.klen`, `.iv`, `.assoc`, `.alen`, `.ptext`, `.plen`, `.ctext`, and `.clen`.

## Control Flow

There is no local runtime control flow. The effective control flow is external: testmgr code later selects one of these template arrays by algorithm name, iterates over its entries, sets the key and IV/tweak, encrypts/decrypts or authenticates, and compares produced output against the embedded expected bytes.

Within the data, ordering is meaningful. The ARIA CBC/CTR templates group cases by key length and increasing input length. The ChaCha/XChaCha templates mix standard-reference vectors with longer regression vectors. The Adiantum templates progress from minimum and odd-size inputs to large-sector-size inputs, including 4096-byte cases that exercise block processing across many internal chunks.

## State And Invariants

- All arrays are `static const`, so the chunk contributes immutable compile-time state to the test manager.
- Plaintext and ciphertext byte-string sizes are intended to match `.len` for `struct cipher_testvec` entries. For AEAD entries, plaintext size is represented by `.plen`, while `.clen` includes ciphertext plus authentication tag.
- ARIA-CBC and ARIA-CTR vectors use ARIA-supported key sizes: 16, 24, and 32 bytes.
- ChaCha20, XChaCha20, XChaCha12, and Adiantum vectors consistently use 32-byte keys.
- ARIA-GCM vectors use a 12-byte IV and 12-byte associated data in both visible cases, with ciphertext length 16 bytes longer than plaintext, consistent with a 16-byte GCM tag.
- Adiantum vectors use 32-byte IV/tweak strings in the test data. The large 1536-byte and 4096-byte entries are especially sensitive to exact byte counts because a missing or extra string fragment would compile but fail runtime tests.

## Dependencies

- The declarations depend on `struct cipher_testvec` and `struct aead_testvec`, which are defined earlier in `testmgr.h` or surrounding test manager code.
- The arrays are consumed by Linux crypto self-test logic, primarily the test manager that maps algorithm names and driver templates to these vector arrays.
- Correctness depends on implementations of ARIA ECB/CBC/CTR/GCM, ChaCha20, XChaCha20, XChaCha12, and Adiantum with XChaCha12/XChaCha20 plus AES.
- Some vectors depend on external specifications or reference sources named in local comments: RFC7539 for ChaCha20, an XChaCha IETF draft for one XChaCha20 vector, modified libsodium for XChaCha12 recomputation, and Google's Adiantum repository for Adiantum vectors.
- The chunk assumes the C compiler concatenates adjacent string literals exactly and preserves embedded NUL bytes in string constants.

## Risks

- Chunk-boundary risk: line 27110 begins inside the third ARIA-CBC vector's `.ptext` literal. The key, IV, and beginning of that plaintext are outside this chunk.
- Chunk-boundary risk: line 33819 ends inside the 4096-byte `adiantum_xchacha20_aes_tv_template[]` `.ctext` literal. The rest of the ciphertext, the `.len = 4096`, and the closing braces are outside this chunk.
- Data corruption risk is high because most entries are large hexadecimal string literals. A one-byte edit, missing quote, or incorrect `.len`/`.plen`/`.clen` silently changes the test oracle or creates a compile/runtime mismatch.
- The repeated ARIA vector structure makes copy/paste errors plausible: a key, IV, plaintext, ciphertext, or length from one key-size group could be accidentally paired with another.
- AEAD vectors must keep authentication tag bytes in `.ctext` and reflect them through `.clen`; treating `.clen` as plaintext length would invalidate ARIA-GCM tests.
- Long ChaCha/XChaCha and Adiantum vectors stress counter carry and multi-block processing. Truncating these literals, especially around chunk boundaries, would weaken coverage or create hard-to-read failures.
- Commented provenance is not machine-checked. The generated or self-made vectors rely on trust in the cited reference calculations.

## Unresolved Cross-Chunk References

- The beginning of `aria_cbc_tv_template[]`, including its declaration and first two complete vectors, is before line 27110.
- The closing portion of the final 4096-byte `adiantum_xchacha20_aes_tv_template[]` entry continues after line 33819.
- Definitions of `struct cipher_testvec`, `struct aead_testvec`, and any helper constants used elsewhere in `testmgr.h` are outside this chunk.
- The test manager tables that bind algorithm names to these templates are outside this line range.
- The actual crypto implementations under test, including ARIA, GCM, ChaCha20, XChaCha20, XChaCha12, and Adiantum internals, are outside this chunk.
- Any per-algorithm test counts or `ARRAY_SIZE(...)` users for these templates are outside this chunk and must be consulted to know exactly how many vectors each algorithm registers.


### chunk_9032c73bd08a_0006 lines 33820-38163

# Chunk Research: chunk_9032c73bd08a_0006

Source: `sources/linux/crypto/testmgr.h`  
Line range: 33820-38163

## Scope

This chunk is the final segment of `testmgr.h`. It contains static Linux crypto self-test fixtures: the tail of an earlier cipher vector table, complete tables for CTS, compression, CRC/xxhash, ESSIV, BLAKE2b, AES-XCTR/HCTR2, and Kerberos AEAD modes, plus the header guard close. There are no executable test routines here; control is data-driven through `struct cipher_testvec`, `struct hash_testvec`, `struct aead_testvec`, and the locally declared `struct comp_testvec`.

## APIs And Data Contracts

- `cts_mode_tv_template[]` at lines 34121-34215 is a `struct cipher_testvec` array for CTS mode using RFC3962-derived AES-CTS cases. It uses `.key`, `.klen`, `.ptext`, `.ctext`, and `.len`, with plaintext sizes around block boundaries: 17, 31, 32, 47, 48, and 64 bytes.
- `COMP_BUF_SIZE` and `struct comp_testvec` at lines 34220-34226 define this chunk's local compression fixture format: fixed 512-byte `input` and `output` buffers plus `inlen` and `outlen`. Compression vectors use embedded string literals and binary byte strings, so consumers must obey explicit lengths rather than C string termination.
- Compression tables include `deflate_comp_tv_template[]`, `deflate_decomp_tv_template[]`, `lzo_comp_tv_template[]`, `lzo_decomp_tv_template[]`, `lzorle_comp_tv_template[]`, `lzorle_decomp_tv_template[]`, `lz4_comp_tv_template[]`, `lz4_decomp_tv_template[]`, `lz4hc_comp_tv_template[]`, `lz4hc_decomp_tv_template[]`, `zstd_comp_tv_template[]`, and `zstd_decomp_tv_template[]` from lines 34233-35642. They provide paired compress/decompress fixtures for known plaintexts and expected compressed streams.
- `crc32_tv_template[]` and `crc32c_tv_template[]` at lines 34469-35342 are `struct hash_testvec` arrays. They cover empty inputs, the ASCII string `abcdefg`, keyed/seeded empty inputs, several 40-byte blocks, a 240-byte aggregate block, and 2048-byte long-message inputs. Expected digests are 4-byte raw outputs.
- `xxhash64_tv_template[]` at lines 35344-35448 is a `struct hash_testvec` table with unkeyed and keyed 64-bit xxhash cases. It covers empty, 1-byte, 14-byte, and 222-byte messages, and uses an 8-byte seed/key for keyed cases.
- `essiv_aes_cbc_tv_template[]` at lines 35645-35854 is a `struct cipher_testvec` array for ESSIV-wrapped AES-CBC. It reuses AES-CBC-like plaintext/key sizes but expects ESSIV-derived IV behavior. Cases include 16-, 24-, and 32-byte AES keys and message lengths from one block up to 496 bytes.
- `essiv_hmac_sha256_aes_cbc_tv_temp[]` at lines 35857-36138 is a `struct aead_testvec` table for authenc-style ESSIV HMAC-SHA256 plus AES-CBC. It embeds an endian-dependent rtnetlink attribute header inside `.key`, then appends HMAC and encryption keys. Vectors exercise `.assoc` lengths of 16 and 24 bytes, plaintext lengths from 16 to 80 bytes, AES key lengths of 16/24/32 bytes, and ciphertext lengths equal to plaintext plus a 32-byte HMAC tag.
- `blake2_ordered_sequence` at lines 36140-36172 is a reusable 256-byte ascending sequence. The BLAKE2b tables from lines 36174-36445 use it as plaintext and/or key for digest sizes 160, 256, 384, and 512 bits.
- `aes_xctr_tv_template[]` at lines 36450-37138 is a `struct cipher_testvec` table for AES-XCTR. It uses 16-byte IVs, AES-128/192/256 keys, and message lengths chosen around block-size boundaries and larger sizes: 1, 15, 16, 17, 31, 48, 128, 255, and 512 bytes.
- `aes_hctr2_tv_template[]` at lines 37143-37810 is a `struct cipher_testvec` table for AES-HCTR2. It uses 32-byte IV/tweak material, AES-128/192/256 keys, and lengths from 16 through 512 bytes, including non-block-aligned 31/255-byte cases. The comment states these were generated using Google's HCTR2 project.
- `AUTHENC_KEY_HEADER(enckeylen)` at lines 37812-37820 abstracts the endian-dependent authenc key header. On little-endian builds it emits `08 00 01 00`, while big-endian builds emit `00 08 00 01`; both concatenate the provided encryption-key length field.
- Kerberos AEAD tables at lines 37822-38161 are `struct aead_testvec` arrays:
  - `krb5_test_aes128_cts_hmac_sha256_128[]` uses RFC8009 AES-128 CTS plus HMAC-SHA256-128 material, with 16-byte integrity key and 16-byte encryption key.
  - `krb5_test_aes256_cts_hmac_sha384_192[]` uses RFC8009 AES-256 CTS plus HMAC-SHA384-192 material, with 32-byte integrity key and 24-byte encryption key material as encoded in the fixture.
  - `krb5_test_camellia_cts_cmac[]` uses RFC6803 Camellia CTS-CMAC vectors for 128- and 256-bit cases.

## Control Flow

There is no direct branching or function execution in this chunk except preprocessor selection. Runtime test control is implied: `testmgr.c` or adjacent registry tables select these arrays by algorithm name, then iterate each vector and call the hash, cipher, compression, or AEAD test runner according to the associated struct type and vector count.

The only local compile-time control flow is endian selection:

- `essiv_hmac_sha256_aes_cbc_tv_temp[]` embeds `#ifdef __LITTLE_ENDIAN` inside each authenc key literal at lines 35859-36100.
- `AUTHENC_KEY_HEADER(enckeylen)` centralizes the same endian split at lines 37812-37820 for Kerberos AEAD vectors.

## State And Invariants

- All fixtures are `static const`, so they contribute read-only test data and no mutable runtime state.
- Length fields are authoritative. Many byte strings contain `\x00`, and some inputs are longer or shorter than natural C string lengths. Correct consumers must use `.len`, `.psize`, `.ksize`, `.plen`, `.clen`, `.alen`, `.inlen`, and `.outlen`.
- Compression inputs and outputs are bounded by `COMP_BUF_SIZE == 512`; all visible compression examples fit that buffer.
- Cipher vectors assume `.len` applies to both plaintext and ciphertext. AEAD vectors use `.clen` for ciphertext plus tag, commonly `plen + tag_len`.
- BLAKE2b vectors use compound literals `(u8[]){ ... }` for `.digest`, requiring C99 compound literal support in the kernel build mode and a visible `u8` typedef from kernel headers.
- The chunk ends with `#endif /* _CRYPTO_TESTMGR_H */` at line 38163, closing the include guard that was opened earlier in the file.

## Dependencies

- Struct definitions for `hash_testvec`, `cipher_testvec`, and `aead_testvec` are declared earlier in `testmgr.h`, outside this chunk.
- The test arrays depend on kernel integer typedefs such as `u8`, endian macros such as `__LITTLE_ENDIAN`, and the crypto test manager's consumers that map algorithm names to these static arrays.
- External algorithm implementations under the Linux crypto API must interpret the algorithm-specific encodings: CTS, ESSIV, authenc, CRC32/CRC32C, xxhash64, BLAKE2b, AES-XCTR, AES-HCTR2, Kerberos CTS-HMAC, and Camellia CTS-CMAC.
- Compression vectors depend on test manager support for DEFLATE, LZO, LZO-RLE, LZ4, LZ4HC, and Zstandard formats and their expected parameterization. The DEFLATE comment fixes parameters to `winbits=-11`, `Z_DEFAULT_COMPRESSION`, and `MAX_MEM_LEVEL`.

## Risks And Edge Cases

- The first visible lines, 33820-34116, are only the tail of a prior cipher vector, apparently a 4096-byte case from `adiantum_xchacha20_aes_tv_template[]`; the table start and semantic label are outside this chunk. A merged report must not treat this as a standalone declaration.
- Endian-sensitive authenc headers are easy to corrupt. A byte-order mismatch in the inline headers or in `AUTHENC_KEY_HEADER()` would make otherwise correct cryptographic outputs fail during setkey parsing.
- Several vectors intentionally test non-block-aligned sizes around 15/16/17, 31/32, and 255/256 boundaries. Implementations that only handle full blocks or that mishandle CTS/tweak modes may pass normal block cases but fail these.
- Long CRC and cipher vectors have large string literals with embedded NUL bytes; editing or reformatting them risks length mismatches that the compiler will not necessarily catch.
- `struct comp_testvec` uses fixed arrays, not pointers. Adding larger compression fixtures would silently require increasing `COMP_BUF_SIZE` or changing the struct contract.
- Some Kerberos AEAD Camellia vectors omit `.assoc`/`.alen`, unlike the AES Kerberos vectors that set a 16-byte IV as associated data. Consumers need to understand whether NULL associated data is intentional for those algorithms.
- The BLAKE2b digest pointers use temporary-looking compound literal syntax, but because the literals occur at file scope they have static storage duration. Moving them into block scope would change lifetime semantics.

## Unresolved Cross-Chunk References

- The declaration that begins before line 33820 must be resolved in the previous chunk to identify the full vector table, its array name, and the earlier key/IV/plaintext context.
- The mapping from these array names to algorithm descriptors and vector counts is outside this chunk, likely in `testmgr.c` or earlier/later generated registry data. This chunk alone does not show which algorithms reference each table.
- Definitions and comments for `struct hash_testvec`, `struct cipher_testvec`, and `struct aead_testvec` are outside the requested line range; this report infers field meaning from their names and visible use.
- The final `#endif` closes a guard opened before this chunk, so whole-file preprocessing correctness depends on earlier chunks.

