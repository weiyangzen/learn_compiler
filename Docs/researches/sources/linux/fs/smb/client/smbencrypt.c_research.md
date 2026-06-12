# Research: sources/linux/fs/smb/client/smbencrypt.c

## Purpose
`smbencrypt.c` implements NT password MD4 hashing support for the CIFS client. Its main exported function converts a password to UTF-16 and hashes it with MD4 to produce the 16-byte NT hash used by legacy SMB authentication flows.

## Important APIs/Data Structures
- `E_md4hash(const unsigned char *passwd, unsigned char *p16, const struct nls_table *codepage)` is the public hashing API.
- Internal `mdfour(unsigned char *md4_hash, unsigned char *link_str, int link_len)` wraps `cifs_md4_init`, `cifs_md4_update`, and `cifs_md4_final`.
- Byte helper macros `CVAL`, `SSVALX`, and `SSVAL` are defined for compatibility, though this file's active logic uses the MD4 and Unicode conversion helpers.
- `__le16 wpwd[129]` bounds password conversion to 128 UTF-16 code units plus terminator.

## Control Flow
`E_md4hash` converts the input password to NT Unicode using `cifs_strtoUTF16`, or treats a null password as an empty string. It then hashes `len * sizeof(__le16)` bytes with `mdfour`, clears the temporary UTF-16 password buffer using `memzero_explicit`, and returns the MD4 helper's status.

`mdfour` initializes the MD4 context, updates it with the provided byte string, finalizes into the caller-provided 16-byte output, logs failures through CIFS debug, and returns the first crypto error encountered.

## Dependencies
- CIFS Unicode conversion from `cifs_unicode.h`.
- CIFS global/debug/protocol headers for logging and surrounding client definitions.
- Common MD4 implementation from `../common/md4.h`.
- Kernel module, slab, FIPS, filesystem, string, random, and kernel headers.

## Integration Points
- Authentication code outside this file calls `E_md4hash` when an NT hash is needed from a plaintext password.
- The output buffer `p16` is caller-owned and must be large enough for the 16-byte MD4 digest.
- The supplied `nls_table` controls how non-ASCII password bytes are converted to UTF-16 before hashing.

## Risks
- MD4 is legacy and may be unavailable or undesirable in FIPS-sensitive configurations; this file logs crypto init/update/final failures but cannot provide a stronger replacement by itself.
- Password length is capped at 128 characters before hashing, matching NT hash expectations but potentially surprising callers.
- Sensitive data handling relies on clearing only the local UTF-16 buffer; callers remain responsible for plaintext password and output hash lifetime.

## Test/Build Signals
- Build should include the common CIFS MD4 implementation and Unicode conversion helpers.
- Unit-style tests can compare known NT hash vectors for ASCII, non-ASCII with selected codepage, empty, and null passwords.
- Security tests should verify `wpwd` is cleared on both success and MD4 failure paths.
