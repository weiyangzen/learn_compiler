# Research: sources/linux/arch/x86/kernel/cpu/microcode/amd_shas.c

## Purpose
This file is a data-only companion to the AMD microcode loader. It provides the sorted allowlist of `patch_id -> SHA-256` digests used to authenticate certain AMD microcode payloads before the loader writes them to hardware.

## Important APIs/Data Structures
- `static const struct patch_digest phashes[]`: the only substantive structure in the file, pairing a microcode patch revision with a 32-byte SHA-256 digest.
- The array is explicitly sorted, which matters because `amd.c` uses `bsearch()` via `cmp_id()` to find entries efficiently.

## Control Flow
There is no standalone control flow here. At runtime `amd.c` includes this file directly, then `verify_sha256_digest()` binary-searches `phashes`, hashes the candidate payload with `sha256()`, and compares the computed digest against the table entry.

## Dependencies
- Depends structurally on `struct patch_digest` and the digest size definition already being visible from `amd.c`.
- Uses no functions of its own and includes no headers because it is textually included into `amd.c`.

## Integration Points
- Integrated by `#include "amd_shas.c"` inside `sources/linux/arch/x86/kernel/cpu/microcode/amd.c`.
- Serves only the SHA-check path guarded by `cpu_has_entrysign()`, `need_sha_check()`, and the `sha_check` runtime flag.

## Risks
- The sorted-order invariant is critical; any out-of-order insertion breaks `bsearch()` lookups and turns valid patches into false negatives.
- Missing entries cause hard patch rejection for affected revisions.
- Because this is compiled by textual inclusion, mismatched assumptions about `struct patch_digest` would fail at compile time rather than link time.

## Test/Build Signals
- Build signal: if `struct patch_digest` layout or digest width changes in `amd.c`, this include will stop compiling cleanly.
- Runtime signal: missing or mismatched entries surface as `No sha256 digest for patch ID` or `SHA256 digest mismatch` messages from `amd.c`.
- Maintenance signal: the file content is purely declarative, so correctness is mostly data-review and runtime validation rather than unit-test driven.
