# Research: sources/linux/scripts/cc-version.sh

## Purpose

`cc-version.sh` identifies the C compiler family and emits its version in the canonical numeric form used by kbuild, while enforcing the kernel's minimum supported compiler version.

## Important APIs and Data Structures

- `get_c_compiler_info()` runs the compiler preprocessor to print `GCC` or `Clang` plus major/minor/patch macros.
- `get_canonical_version()` converts `x.y.z` to `10000*x + 100*y + z`.
- `min-tool-version.sh` provides the minimum supported `gcc` or `llvm` version.
- Output format is `<name> <canonical-version>`.

## Control Flow

The script stores the original compiler command, evaluates compiler macros through the provided command, maps GCC and Clang to their minimum-version keys, canonicalizes both detected and minimum versions, and exits with a formatted error if the compiler is too old. Unknown compiler macro output is rejected.

## Dependencies

It depends on POSIX shell, compiler preprocessing with `-E -P -x c -`, arithmetic expansion, and sibling `min-tool-version.sh`. Multi-word compiler commands are supported by passing `"$@"`.

## Integration Points

kbuild uses this script for compiler detection and version gating. The numeric output feeds make logic that enables or disables compiler-specific flags and features.

## Risks

Wrapper commands must pass preprocessing arguments through faithfully. Non-GCC/Clang compilers are rejected even if compatible. Canonical version parsing assumes three numeric components, so unusual compiler macro values can break arithmetic.

## Test and Build Signals

Signals include correct output for supported GCC and Clang versions, clear failure diagnostics for too-old compilers, and kbuild selecting compiler flags based on the emitted name/version pair.
