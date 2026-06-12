# Research: sources/linux/scripts/min-tool-version.sh

## Purpose
`min-tool-version.sh` prints the minimum supported version for selected kernel build tools.

## Important APIs/Data Structures
The API is `min-tool-version.sh <toolname>`. Supported tool names are `binutils`, `gcc`, `llvm`, `rustc`, and `bindgen`. `ARCH` and `SRCARCH` adjust GCC and LLVM answers for parisc64 and LoongArch.

## Control Flow
The script validates exactly one argument, dispatches through a case statement, echoes the version, or errors on unknown tools.

## Dependencies
It uses POSIX shell only.

## Integration Points
It is consumed by Kbuild/version checks and is tied to the documented minimums in `Documentation/process/changes.rst`.

## Risks
Hardcoded versions can drift from documentation or from architecture-specific compiler requirements. Unknown tool names are fatal.

## Test/Build Signals
Expected output is a single version string and zero exit status. Unknown tools print `<tool>: unknown tool` and exit nonzero.
