# Research: sources/linux/crypto/asymmetric_keys/verify_pefile.c

## Purpose
Verifies Authenticode-style signatures on PE binaries by parsing the PE container, extracting the embedded PKCS#7 signature, parsing Microsoft indirect-data metadata, recomputing the canonical PE digest, and validating trust.

## Important APIs/data structures
- `struct pefile_context` from `verify_pefile.h`: carries PE layout offsets plus digest metadata extracted from the Microsoft code-signing payload.
- `pefile_parse_binary()`: validates DOS/PE headers and locates the certificate table.
- `pefile_strip_sig_wrapper()`: removes the `WIN_CERTIFICATE` wrapper and sanity-checks the remaining PKCS#7 blob.
- `pefile_digest_pe_contents()` / `pefile_digest_pe()`: recompute the PE-image digest while omitting checksum and certificate regions.
- Exported entry point `verify_pefile_signature()`.

## Control flow
- `verify_pefile_signature()` zeroes a `pefile_context` and parses the binary structure.
- It strips the PE signature wrapper, then calls `verify_pkcs7_signature()` with `mscode_parse` as the content callback so the Microsoft indirect-data payload populates `ctx->digest` and `ctx->digest_algo`.
- After PKCS#7 verification and trust validation succeed, it recomputes the canonical PE digest:
  - header bytes excluding checksum and certificate directory,
  - section data in canonicalized order,
  - trailing bytes after the certificate table.
- The computed digest is compared to the digest extracted from the Authenticode payload.

## Dependencies
- PE format definitions from `<linux/pe.h>`.
- PKCS#7 verification framework and `mscode_parser.c`.
- Kernel shash hashing APIs.

## Integration points
- Acts as the top-level signed PE verification entry point for kernel consumers such as kexec or module-like PE verification flows.
- Delegates content parsing to `mscode_parse()` and trust/signature verification to the generic PKCS#7 stack.

## Risks
- Canonicalization rules are format-sensitive; hashing the wrong byte ranges would invalidate legitimate signatures or accept malformed binaries.
- The code tolerates some real-world signing-tool quirks, which increases compatibility but also complicates the parser surface.
- Digest verification depends on both the PE parser and the PKCS#7/Microsoft indirect-data parser agreeing on the same hash algorithm and content interpretation.

## Test/build signals
- Build signal: compiled only when `CONFIG_SIGNED_PE_FILE_VERIFICATION` is enabled.
- Runtime signal: returns differentiated errors such as `-ENODATA`, `-ELIBBAD`, `-EKEYREJECTED`, `-ENOKEY`, and `-ENOPKG`.
- No file-local selftests are present in the listed subset.
