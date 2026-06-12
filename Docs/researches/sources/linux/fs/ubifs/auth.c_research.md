# Research: sources/linux/fs/ubifs/auth.c

## Purpose
`auth.c` implements UBIFS authentication helpers. It hashes UBIFS nodes, calculates and verifies HMACs, prepares authentication nodes, verifies signed superblocks, initializes crypto state from kernel keys, and releases authentication resources.

## Important APIs/data structures
Important functions include `__ubifs_node_calc_hash()`, `ubifs_prepare_auth_node()`, `__ubifs_hash_get_desc()`, `ubifs_bad_hash()`, `__ubifs_node_check_hash()`, `ubifs_sb_verify_signature()`, `ubifs_init_authentication()`, `__ubifs_exit_authentication()`, `__ubifs_node_insert_hmac()`, `__ubifs_node_verify_hmac()`, `__ubifs_shash_copy_state()`, `ubifs_hmac_wkm()`, and `ubifs_hmac_zero()`. Key fields in `struct ubifs_info` include `auth_hash_name`, `auth_key_name`, `auth_hash_algo`, `hash_tfm`, `hmac_tfm`, `hash_len`, `hmac_desc_len`, `authenticated`, and `log_hash`.

## Control flow
Initialization validates the configured hash name, builds an HMAC algorithm name, requests a logon key, checks payload availability, allocates hash and HMAC shash transforms, validates digest sizes against UBIFS array limits, sets the HMAC key, marks the filesystem authenticated, and creates a log hash descriptor. Cleanup frees transforms and the descriptor.

Node hash checking calculates a digest over the full node length from the common header and compares it with the expected hash. Auth-node preparation copies an in-progress hash state, finalizes it, HMACs the resulting hash, fills the auth node type, and prepares the node for writing. HMAC insertion and verification deliberately exclude the magic/CRC area and the embedded HMAC bytes. Superblock signature verification scans after the superblock node, validates a signature node, and calls PKCS#7 verification.

## Dependencies
The file depends on Linux crypto shash APIs, keyrings/logon keys, PKCS#7 verification, asymmetric key support, UBIFS scan/read/prepare helpers, and constant-time comparison helpers.

## Integration points
Mount/authentication setup calls `ubifs_init_authentication()`. Node read/write paths call hash and HMAC helpers. Commit/log code can use `log_hash` and auth nodes. Signed image support integrates through `ubifs_sb_verify_signature()`.

## Risks
Wrong key or algorithm setup makes authenticated images fail to mount. Digest-size checks protect fixed UBIFS arrays. HMAC coverage intentionally skips mutable header fields and the HMAC slot; incorrect offsets would invalidate security. Signature length validation is critical when parsing flash data.

## Test/build signals
Build signals require `CONFIG_UBIFS_FS_AUTHENTICATION`. Runtime signals include mounting authenticated images, wrong-key rejection, hash mismatch diagnostics, superblock PKCS#7 verification success/failure, and HMAC verification failures returning `-EPERM`.
