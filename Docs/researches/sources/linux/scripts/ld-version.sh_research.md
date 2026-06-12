# Research: sources/linux/scripts/ld-version.sh

## Purpose
`ld-version.sh` identifies the linker implementation and verifies it meets the kernel's minimum supported version.

## Important APIs/Data Structures
It defines `get_canonical_version()` to convert `x.y.z` into a numeric version. It recognizes GNU ld as `BFD`, rejects GNU gold, recognizes LLVM `LLD`, and calls `min-tool-version.sh` for required versions.

## Control Flow
The script runs the candidate linker with `--version`, parses the first line, extracts implementation and version, strips distro suffixes, canonicalizes current and minimum versions, errors if too old, and prints `<name> <canonical-version>` on success.

## Dependencies
It depends on POSIX shell, the linker executable passed as arguments, and sibling `min-tool-version.sh`.

## Integration Points
Kbuild uses this output to set linker capability/version variables before linking the kernel.

## Risks
Version parsing is sensitive to linker banner format. Gold is explicitly unsupported for kernel proper linking. Development snapshot suffixes are intentionally ignored.

## Test/Build Signals
Pass signal is output such as `BFD 23500` or `LLD 170000`; failure prints an old/unknown linker diagnostic.
