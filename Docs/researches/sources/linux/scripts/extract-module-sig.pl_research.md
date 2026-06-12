# Research: sources/linux/scripts/extract-module-sig.pl

## Purpose
`extract-module-sig.pl` reads a signed kernel module and emits selected portions of the appended module signature block. It can output the unsigned module, all signature data, descriptor fields, signer name, key ID, or raw signature/PKCS#7 message.

## Important APIs/data structures
- `$magic_number` is `~Module signature appended~\n`.
- The 12-byte descriptor is unpacked as `algo`, `hash`, `id_type`, `name_len`, `kid_len`, and `sig_len`.
- CLI part flags are `-0`, `-a`, `-d`, `-n`, `-k`, and `-s`.

## Control flow
The script validates two arguments, reads the entire module in binary mode, verifies the magic at EOF, steps backward to parse the descriptor, then steps backward through signature, key ID, and signer name blocks. It writes the requested part to stdout and diagnostic details to stderr.

## Dependencies
It depends on Perl core features only (`strict`, `warnings`, binary `sysread`, `unpack`, `substr`).

## Integration points
It integrates with module signing workflows and test/debug scripts that need to inspect or strip appended signatures from `.ko` files.

## Risks
The script reads the whole module into memory. Unknown `id_type` is reported but not fatal. If the requested part flag is invalid, the script produces no explicit error after parsing.

## Test/build signals
Signals include correct descriptor output for known signed modules, exact unsigned-module byte preservation with `-0`, and expected failure on missing magic or insufficient trailing data.
