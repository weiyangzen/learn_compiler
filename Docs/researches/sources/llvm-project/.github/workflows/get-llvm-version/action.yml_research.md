# Research: sources/llvm-project/.github/workflows/get-llvm-version/action.yml

## Purpose
Composite action that extracts LLVM major, minor, patch, and full version from checked-out sources.

## Important APIs/data structures
Outputs are `major`, `minor`, `patch`, and `full-no-suffix`; the action assumes `llvm/utils/release/get-llvm-version.sh` exists in `GITHUB_WORKSPACE`.

## Control flow
A bash step iterates over version components, writes them to `$GITHUB_OUTPUT`, then writes the complete version without suffix.

## Dependencies
Depends on a prior checkout of llvm-project and the release helper shell script.

## Integration points
Used by release and ABI workflows to derive baseline refs, package names, and version metadata.

## Risks
Fails if invoked before checkout or from a sparse checkout lacking `llvm/utils/release/get-llvm-version.sh`; typo in output description does not affect behavior.

## Test/build signals
Consumers validate it when expected outputs are non-empty and downstream version-sensitive steps run.
