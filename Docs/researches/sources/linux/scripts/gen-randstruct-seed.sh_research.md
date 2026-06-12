# Research: sources/linux/scripts/gen-randstruct-seed.sh

## Purpose
`gen-randstruct-seed.sh` generates random seed material for randstruct builds and prints both the seed and its SHA-256 hash.

## Important APIs/Data Structures
The script has two variables: `SEED`, filled from 32 bytes of `/dev/urandom` formatted as hex, and `HASH`, computed as `sha256sum` of the seed string.

## Control Flow
It reads entropy with `od`, strips spaces/newlines with `tr`, hashes the resulting hex string, then prints `SEED HASH` on one line.

## Dependencies
It depends on POSIX shell plus `od`, `tr`, `sha256sum`, `cut`, and `/dev/urandom`.

## Integration Points
Kernel randstruct build logic can use the seed for randomized structure layout and the hash for reproducible reporting without exposing only the hash.

## Risks
Output reproducibility intentionally depends on system entropy. Minimal systems without `sha256sum` or `/dev/urandom` will fail. The script does not set `set -e`, so pipeline command failures may be less explicit.

## Test/Build Signals
Run the script and verify it prints two whitespace-separated hex strings, with the first 64 hex characters from 32 bytes of entropy and the second a 64-character SHA-256 digest.
