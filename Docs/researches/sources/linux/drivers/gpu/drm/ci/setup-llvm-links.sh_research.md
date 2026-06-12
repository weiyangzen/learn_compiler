# Research: sources/linux/drivers/gpu/drm/ci/setup-llvm-links.sh

## Purpose
This helper creates unversioned LLVM tool symlinks for a selected `LLVM_VERSION`, making kernel build commands that expect generic tool names resolve to the pinned version.

## Important APIs/Data Structures
- `LLVM_VERSION` selects the suffixed tool binaries.
- The script operates on LLVM tools such as `clang++`, `clang`, `ld.lld`, `lld`, `llvm-ar`, `llvm-nm`, `llvm-objcopy`, `llvm-readelf`, and `llvm-strip`.
- Symlink names provide the unversioned command surface directly in `/usr/bin`.

## Control Flow
With strict shell options enabled, the script creates or replaces `/usr/bin` symlinks for each expected LLVM command, pointing them at the matching versioned binary discovered with `which`.

## Dependencies
It depends on LLVM packages for the selected version already being installed and on permission to replace symlinks in `/usr/bin`.

## Integration Points
Device-tree and KUnit CI jobs install versioned LLVM packages; this helper supports build paths that need consistent unversioned tool names.

## Risks
If a versioned LLVM binary is missing, link creation or later builds fail. Because links are written in `/usr/bin`, accidental replacement of an existing tool path affects all later commands in the job. Tool lists can drift as kernel build requirements change.

## Test/Build Signals
Signals are verbose `ln -svf` lines for `/usr/bin` symlinks pointing at `${tool}-${LLVM_VERSION}` binaries and subsequent kernel builds using the intended LLVM version.
