# Research: sources/linux/security/ipe/digest.c
## Purpose
This file provides digest parsing, comparison, freeing, and audit formatting for IPE policy properties.

## Important APIs/Data Structures
- `struct digest_info` stores algorithm name, digest bytes, and digest length.
- `ipe_digest_parse()` parses `<alg_name>:<hex>` strings into allocated digest objects.
- `ipe_digest_eval()` compares algorithm, length, and bytes.
- `ipe_digest_free()` releases digest objects safely.
- `ipe_digest_audit()` writes `<alg_name>:<hex>` into an audit buffer.

## Control Flow
Parsing allocates the wrapper, splits on the first colon, duplicates the algorithm string, allocates enough bytes for the hex digest, and calls `hex2bin()`. Any failure frees partial allocations and returns an error pointer.

## Dependencies
The file depends on Linux hex helpers, allocation APIs, audit logging, and `policy.h` type context through the header.

## Integration Points
`policy_parser.c` uses `ipe_digest_parse()` for dm-verity and fs-verity digest properties. `eval.c` uses `ipe_digest_eval()` to compare policy values against runtime trust-provider digests. `audit.c` uses `ipe_digest_audit()`.

## Risks
The parser computes `(raw_digest_len + 1) / 2`; odd-length hex strings rely on `hex2bin()` behavior and are rejected on conversion failure. Algorithm names are string-compared, so naming must match runtime providers exactly.

## Test/Build Signals
Signals include parser acceptance of valid `sha256:<hex>` values, rejection of missing separators or invalid hex, correct equality/inequality comparisons, and audit output matching parser format.
