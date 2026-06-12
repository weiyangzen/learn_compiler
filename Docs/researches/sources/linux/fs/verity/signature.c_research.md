# Research: sources/linux/fs/verity/signature.c

## Purpose
`signature.c` implements optional built-in fs-verity signature verification. It verifies PKCS#7 signatures over formatted fs-verity file digests using a dedicated `.fs-verity` keyring and can enforce that all verity files have valid built-in signatures.

## Important APIs/data structures
The public internal APIs are `fsverity_verify_signature()` and `fsverity_init_signature()`. Global state includes `fsverity_require_signatures` and `fsverity_keyring`. Verification formats the signed data as `struct fsverity_formatted_digest`, including magic, algorithm, digest size, and digest bytes.

## Control flow
If no signature is present, `fsverity_verify_signature()` either accepts the file or rejects it with `-EPERM` when `require_signatures` is set. If a signature is present but the keyring is empty, it returns `-ENOKEY` without invoking the PKCS#7 parser. Otherwise it allocates a formatted digest, verifies the PKCS#7 signature against the fs-verity keyring, logs detailed failure causes, and exposes valid signatures to LSMs through `security_inode_setintegrity()`. Initialization allocates the root-owned `.fs-verity` keyring.

## Dependencies
The file depends on keyrings, PKCS#7/system data verification, credentials, LSM integrity hooks, allocation helpers, and fs-verity digest/hash metadata. It is compiled only when `CONFIG_FS_VERITY_BUILTIN_SIGNATURES` is enabled.

## Integration points
`open.c` calls `fsverity_verify_signature()` while creating `fsverity_info`, so signature policy affects both enabling and opening verity files. `init.c` registers the signature sysctl and initializes the keyring. LSMs can consume the integrity label set for valid built-in signatures.

## Risks
Signature policy is security-sensitive. Empty-keyring handling deliberately avoids unnecessary parser exposure. The function verifies signatures even when signatures are not required because LSM policies may rely on the result. The formatted digest fields and algorithm numbering must match userspace signing tools. Keyring permissions determine who can add trust anchors.

## Test/build signals
Tests should cover unsigned files with `require_signatures=0` and `1`, signed files with empty keyring, unknown certificate, malformed PKCS#7, incorrect signature, valid signature, and LSM integrity exposure. Build coverage requires `CONFIG_FS_VERITY_BUILTIN_SIGNATURES=y`.
