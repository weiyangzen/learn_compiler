# Research: sources/linux/security/integrity/ima/ima_template_lib.c
## Purpose
This file implements the field initialization, parsing, and display library used by IMA templates. It converts event data into typed `ima_field_data` blobs and renders those blobs in ASCII or binary measurement-list formats.

## Important APIs/Data Structures
- Display helpers include `ima_show_template_digest()`, `ima_show_template_digest_ng()`, `ima_show_template_digest_ngv2()`, `ima_show_template_string()`, `ima_show_template_sig()`, `ima_show_template_buf()`, and `ima_show_template_uint()`.
- `ima_parse_buf()` is the shared length/data parser for binary template and kexec buffers.
- Field initializers include digest, name, signature, buffer, modsig, EVM signature, inode uid/gid/mode, and protected-xattr field builders.
- Local format enums distinguish raw digests, algorithm-prefixed digests, type-and-algorithm digests, strings, hex blobs, and integers.

## Control Flow
Template field callbacks receive `struct ima_event_data` and fill one `struct ima_field_data`. Digest callbacks choose stored file hashes, boot aggregate recalculation, fs-verity digest typing, violation placeholders, or appended-signature digests. Name callbacks prefer supplied filenames but can snapshot dentries. Signature and xattr callbacks copy relevant xattr/modsig data if present. Show callbacks format fields according to the requested ASCII or binary mode and canonical endian setting.

## Dependencies
The file depends on IMA hashing helpers, file hash calculation, boot aggregate calculation, modsig helpers, EVM xattr APIs, VFS xattr access, seq_file output, hash algorithm names and digest sizes, and canonical format globals.

## Integration Points
`ima_template.c` registers these callbacks in template descriptors. Measurement list readers call the show helpers. Kexec restore code uses `ima_parse_buf()`. Policy validation indirectly relies on these field IDs when recommending `d-ngv2` or `d-modsig` fields.

## Risks
Field lengths are serialized and parsed across boots, so off-by-one and endian mistakes can break measurement replay. String fields replace spaces with underscores for ASCII parseability, which changes displayed event names. Missing file context causes some optional fields to become empty rather than hard failures. Digest type/algorithm prefixes must remain compatible with userspace measurement parsers.

## Test/Build Signals
Validation should include ASCII and binary measurement output for all built-in templates, violation events, boot aggregate events, fs-verity events, appended-signature events, EVM portable signatures, canonical format output, and malformed buffer parsing through `ima_parse_buf()`.
