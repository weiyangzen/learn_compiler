# Research: sources/linux/scripts/rustc-version.sh

## Purpose
`rustc-version.sh` prints the Rust compiler version as a canonical numeric value suitable for shell comparisons.

## Important APIs/Data Structures
The script accepts the rustc command as `"$@"`. `get_canonical_version()` converts `x.y.z` to `100000*x + 100*y + z`, giving Rust enough room for three-digit minor versions.

## Control Flow
It runs `"$@" --version`, splits the first line into shell words, and canonicalizes the second field. If rustc cannot run, it prints `0` and exits nonzero.

## Dependencies
It depends on POSIX shell and rustc output beginning with `rustc <version>`.

## Integration Points
Kbuild can call this to compare the configured Rust compiler against minimum versions without parsing strings in Makefiles.

## Risks
The parser trusts positional output and does not validate that the second field is strictly `x.y.z`; unusual wrappers may trigger arithmetic errors.

## Test/Build Signals
Success is a numeric version string on stdout and zero status. Failure is `0` on stdout and exit status 1.
