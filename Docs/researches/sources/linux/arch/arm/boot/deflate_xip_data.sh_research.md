# Research: sources/linux/arch/arm/boot/deflate_xip_data.sh

## Purpose
Post-processes an ARM `xipImage` by replacing its trailing `.data` region with a gzip-compressed form while preserving the executable-in-place prefix.

## Important APIs/Data Structures
The script interface is positional: `$1` is `VMLINUX` and `$2` is `XIPIMAGE`. Internally it defines `sym_val()` to read symbol addresses via `$NM`, and it uses `$KGZIP`, `$CONFIG_SHELL`, `scripts/file-size.sh`, and `dd` for the actual file manipulation.

## Control Flow
The script resolves `__data_loc`, `_edata_loc`, and `_xiprom` from `vmlinux`, converts them into file offsets, verifies that `.data` extends to the end of `xipImage`, then copies the prefix bytes unchanged and pipes the `.data` tail through gzip into a temporary file. On success it atomically replaces the original image with the compressed variant; on signal failure it cleans up the temp file.

## Dependencies
Depends on shell utilities `nm`, `sed`, `dd`, and `mv`, on the kernel helper `scripts/file-size.sh`, and on build variables such as `KBUILD_VERBOSE`, `NM`, `KGZIP`, `CONFIG_SHELL`, and `srctree` being populated by Kbuild.

## Integration Points
This script is a build-stage transformation in the ARM XIP image pipeline. It uses linker symbols from `vmlinux` to reason about binary layout and then rewrites the produced image artifact without requiring a bespoke ELF parser.

## Risks
The logic assumes `.data` runs to the exact end of `xipImage`; any layout change breaks the script. It also trusts symbol names and shell arithmetic, so toolchain output drift or missing environment variables can cause either hard failure or wrong offsets.

## Test/Build Signals
A successful run exits cleanly and leaves a rewritten `xipImage` in place. The explicit end-of-file validation and the error messages for missing symbols are the main build-time diagnostics when the expected XIP layout no longer holds.
