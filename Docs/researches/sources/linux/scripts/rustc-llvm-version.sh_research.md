# Research: sources/linux/scripts/rustc-llvm-version.sh

## Purpose
`rustc-llvm-version.sh` prints the LLVM version embedded in a Rust compiler as a six-digit canonical integer.

## Important APIs/Data Structures
The script accepts the rustc command as `"$@"`. `get_canonical_version()` maps `x.y.z` to `10000*x + 100*y + z`, matching other kernel version comparison helpers.

## Control Flow
It runs `"$@" --version --verbose`, greps for an `LLVM` line containing a semantic version, uses positional fields from that line, and prints the canonical form. If no version is found, it prints `0` and exits nonzero.

## Dependencies
It depends on POSIX shell, `grep -E`, and rustc verbose version output containing an LLVM version in the expected field position.

## Integration Points
Kbuild version checks can use this output for numeric comparisons with minimum LLVM requirements.

## Risks
Rustc output format changes or localized output may cause false `0` results. The six-digit encoding assumes minor and patch values remain below 100.

## Test/Build Signals
Expected success is a numeric value such as `180100` for LLVM 18.1.0. A printed `0` with exit status 1 signals unavailable or unparsable LLVM version data.
