# Research: sources/linux/scripts/file-size.sh

## Purpose
`file-size.sh` prints the byte size of a file in a small shell-only way suitable for build scripts.

## Important APIs/data structures
- `set -- $(ls -dn "$1")` parses numeric `ls` output into positional fields.
- Field `$5` is printed as the file size.

## Control flow
The script runs `ls -dn` on its first argument, assigns the whitespace-separated output to shell positional parameters, and prints the fifth field.

## Dependencies
It depends on `/bin/sh`, `ls`, and standard `ls -dn` field ordering.

## Integration points
It can be used by Kbuild rules that need a portable file-size query without relying on a particular `stat` implementation.

## Risks
Parsing `ls` output is generally brittle, though `-n` keeps owner/group numeric and normalizes the expected fields. It does not validate missing or multiple arguments.

## Test/build signals
The expected signal is printing the same byte count as `wc -c < file` for regular files used by build rules.
