# Research: sources/linux/scripts/setlocalversion

## Purpose
`setlocalversion` computes the kernel release suffix from localversion files, `CONFIG_LOCALVERSION`, `LOCALVERSION`, and Git state.

## Important APIs/Data Structures
Key functions are `usage()`, `try_tag()`, `scm_version()`, and `collect_files()`. Important inputs are `KERNELVERSION`, optional `--no-local`, source tree path, `include/config/auto.conf`, `CONFIG_LOCALVERSION_AUTO`, `LOCALVERSION`, and Git tags derived from `KERNELVERSION` and localversion files.

## Control Flow
The script validates arguments and `KERNELVERSION`, collects localversion fragments from build and source trees, optionally emits only kernel plus SCM version for `--no-local`, then reads config local version settings. `scm_version()` checks whether Git `HEAD` is exactly at or past a usable annotated tag and appends commit count, abbreviated hash, and `-dirty` when needed.

## Dependencies
It depends on POSIX shell, Git, `sed`, `cat`, and Kbuild-prepared `include/config/auto.conf` unless `--no-local` is used.

## Integration Points
Kbuild uses this script to form `KERNELRELEASE` and version strings embedded in builds and module paths.

## Risks
Git checks deliberately avoid writes, but fallback dirty detection can be stale if the index is outdated. Tag derivation has kernel-specific rules and can mislead if localversion fragments do not match annotated tags.

## Test/Build Signals
Success prints exactly one version string. Missing `KERNELVERSION` or absent `include/config/auto.conf` produce clear errors. Repository dirty state should add `-dirty` or `+` depending on config and environment.
