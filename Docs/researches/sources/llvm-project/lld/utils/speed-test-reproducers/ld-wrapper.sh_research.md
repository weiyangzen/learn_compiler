# Research: sources/llvm-project/lld/utils/speed-test-reproducers/ld-wrapper.sh

## Purpose
This shell wrapper runs lld inside the Nix speed-test reproducer workflow, captures an LLD reproducer tarball, compresses it, embeds it into the output binary, and falls back to `ld.bfd` when lld cannot link the package.

## Important APIs/Data Structures
- Inputs are expanded through `expandResponseParams "$@"` from Nix support utilities.
- Key shell variables are `output`, `should_add_repro`, `newparams`, `LLD_REPRODUCE`, and `exitcode`.
- Template substitutions include `@shell@`, `@out@`, `@targetPrefix@`, and `@lz4@`.

## Control Flow
- Source Nix utility helpers, expand response parameters, and scan arguments to find `-o` output while suppressing reproducer embedding for `-r` or `--version`.
- Replace arguments with `.nolldrepro` variants when present, set `LLD_REPRODUCE`, and call `nix-wrap-lld`.
- On success, compress and add the `.lld_repro` section with objcopy; on failure, retry with `ld.bfd`; finally remove the reproducer tarball and exit with the selected status.

## Dependencies
- Requires Nix support utilities, target-prefixed `nix-wrap-lld`, `objcopy`, optional `ld.bfd`, and `lz4`.
- Depends on lld honoring the `LLD_REPRODUCE` environment variable.

## Integration Points
- Integrates speed-test binary outputs with embedded lld reproducer data, allowing later benchmark extraction.
- The `.nolldrepro` rename convention prevents recursively embedding repro sections into subsequent links.

## Risks
- Argument parsing is simple and only tracks the previous argument for `-o`; uncommon output-flag spellings may not be recognized.
- Fallback to `ld.bfd` can hide lld incompatibilities if callers only inspect the final binary.

## Test/Build Signals
- Runtime signal is exit status from `nix-wrap-lld` or fallback `ld.bfd`.
- Successful lld links should leave the requested output plus an embedded `.lld_repro` section and no loose reproducer tarball.
