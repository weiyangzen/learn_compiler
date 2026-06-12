# Research: sources/linux/arch/powerpc/tools/checkpatch.sh

## Purpose
This script is a PowerPC-maintainer wrapper around the kernel’s `scripts/checkpatch.pl`, baking in the subsystem’s preferred lint settings and ignore list.

## Important APIs/data structures
- `script_base=$(realpath $(dirname $0))` resolves the wrapper directory.
- Final `exec` invokes `../../../scripts/checkpatch.pl` with:
  - `--subjective`
  - `--no-summary`
  - `--show-types`
  - a PowerPC-specific ignore list including `ARCH_INCLUDE_LINUX`, `BIT_MACRO`, `COMPARISON_TO_NULL`, `DT_SPLIT_BINDING_PATCH`, and others.
- `$@` passes through caller-supplied targets/options.

## Control flow
- Computes its own directory.
- Replaces itself with `checkpatch.pl` via `exec`, so return status and output are entirely from the underlying script after option injection.

## Dependencies
- `realpath`
- `scripts/checkpatch.pl` in the kernel tree
- Perl runtime through the underlying script

## Integration points
- Used by developers rather than the build itself, but standardizes style review for PowerPC patches.
- The ignore list documents stylistic exceptions accepted by the arch maintainers.

## Risks
- Relative pathing assumes the script remains under `arch/powerpc/tools`.
- The ignore list can drift from maintainer intent if `checkpatch.pl` evolves or if new warnings become relevant.

## Test/build signals
- No direct build signal.
- Practical signal is consistent checkpatch output with subsystem-specific suppressions.
