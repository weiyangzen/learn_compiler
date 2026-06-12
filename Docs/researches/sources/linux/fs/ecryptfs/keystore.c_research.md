# Research: sources/linux/fs/ecryptfs/keystore.c

## Purpose

`keystore.c` implements eCryptfs in-kernel key management and packet handling. It parses and writes OpenPGP-inspired authentication-token packets, locates authentication tokens in mount state or the kernel keyring, encrypts/decrypts file encryption keys, and implements the tag 70 filename-encryption packet format.

## Important APIs/Data Structures

- `ecryptfs_parse_packet_length()` and `ecryptfs_write_packet_length()` encode/decode one- and two-byte packet lengths.
- `ecryptfs_keyring_auth_tok_for_sig()` requests user or encrypted keys by signature and validates the embedded `struct ecryptfs_auth_tok`.
- `ecryptfs_parse_packet_set()` parses tag 1 private-key packets, tag 3 passphrase packets, and tag 11 signature literals to recover a file encryption key.
- `ecryptfs_generate_key_packet_set()` writes metadata packets for each key signature associated with an inode.
- `ecryptfs_write_tag_70_packet()` and `ecryptfs_parse_tag_70_packet()` handle FNEK-based encrypted filenames.
- `ecryptfs_add_keysig()` and `ecryptfs_add_global_auth_tok()` populate per-file and mount-wide key-signature lists.
- Cache globals include `ecryptfs_auth_tok_list_item_cache`, `ecryptfs_key_record_cache`, `ecryptfs_key_sig_cache`, and `ecryptfs_global_auth_tok_cache`.

## Control Flow

For reading metadata, `crypto.c` calls `ecryptfs_parse_packet_set()`. This scans packet bytes, builds a temporary auth-token candidate list, finds a matching real auth token from mount global auth tokens or the keyring, then decrypts the encrypted FEK. Passphrase tokens decrypt in-kernel with the configured cipher; private-key tokens send tag 64 requests to userspace and parse tag 65 responses. After a FEK is recovered, the function computes the root IV and initializes the crypto context.

For writing metadata, `ecryptfs_generate_key_packet_set()` walks `crypt_stat->keysig_list`, finds each global auth token, and writes either tag 3 plus tag 11 for passphrase tokens or tag 1 for private-key tokens. Private-key packet creation can call userspace by sending tag 66 and parsing tag 67.

For filename encryption, tag 70 writing looks up the FNEK auth token, prepares a block-aligned buffer containing a deterministic nonzero prefix and the filename, encrypts it with the mount filename cipher/key, and writes the packet. Tag 70 parsing validates the packet, locates the FNEK token, decrypts, finds the zero separator, and returns the plaintext filename.

## Dependencies

This file depends on kernel keyrings, optional encrypted-key support through header helpers, Linux crypto skcipher APIs, scatterlists, random data, eCryptfs packet/cipher helpers from `crypto.c`, messaging helpers from `messaging.c`, and caches initialized by `main.c`.

## Integration Points

`main.c` registers mount signatures through `ecryptfs_add_global_auth_tok()` and validates keys through `ecryptfs_keyring_auth_tok_for_sig()`. `crypto.c` calls packet generation/parsing for file metadata and tag 70 filename operations. Optional userspace public-key operations integrate through `ecryptfs_send_message()` and `ecryptfs_wait_for_response()`.

## Risks

Packet parsing is boundary-sensitive and must reject truncated or oversized packets. The code supports only one- and two-byte packet lengths; five-byte lengths are rejected. Key semaphore and key reference ownership must stay paired across success and error paths. Filename encryption supports password tokens only. Public-key operations depend on a responsive userspace daemon, so missing or delayed daemon responses make metadata operations fail. The listed snapshot contains suspicious format/logging argument duplication in one error path and should be built with warnings enabled.

## Test/Build Signals

Build signals include successful compilation against keyring, skcipher, and optional messaging configurations. Runtime tests should cover mounting with passphrase auth tokens, creating and reopening files, multiple key signatures, missing/expired/revoked keys, private-key paths with and without a userspace daemon, malformed tag 1/3/11/70 packets, filename encryption and decryption, and xattr/header metadata packet round trips.
