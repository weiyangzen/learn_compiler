# Research: sources/linux/scripts/Makefile.btf

## Purpose
`Makefile.btf` computes flags for BTF generation through `pahole` and for resolving BTF IDs.

## Important APIs/data structures
It exports `PAHOLE_FLAGS` and `RESOLVE_BTFIDS_FLAGS`. It uses `CONFIG_PAHOLE_VERSION`, `CONFIG_PAHOLE_HAS_LANG_EXCLUDE`, `CONFIG_WERROR`, `KBUILD_EXTMOD`, `KBUILD_VERBOSE`, and make job flags.

## Control flow
The makefile selects old-style `pahole` flags for versions up to 1.25 and `--btf_features` for newer versions, then conditionally adds Rust language exclusion and resolver strictness/verbosity flags.

## Dependencies
It depends on `pahole`, `resolve_btfids`, version comparisons from `Kbuild.include`, and debug-info/BTF configuration.

## Integration points
Final vmlinux and module BTF generation scripts consume these exported flags.

## Risks
Version-dependent feature flags are fragile; using unsupported `pahole` flags would fail BTF generation. Job extraction from `MAKEFLAGS` assumes a simple `-jN` form.

## Test/build signals
Build logs should show `pahole` invoked with selected features and `resolve_btfids` respecting fatal-warning or distillation flags.
