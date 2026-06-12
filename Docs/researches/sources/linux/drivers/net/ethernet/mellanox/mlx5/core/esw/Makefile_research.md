# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/esw/Makefile

## Purpose
This Makefile fragment contributes build flags for the mlx5 E-Switch subdirectory. Its only functional line adds the parent mlx5 core directory to the C compiler include path.

## Important APIs/Data Structures
- `subdir-ccflags-y += -I$(src)/..` tells Kbuild to compile files in `core/esw/` and children with `core/` available as an include directory.
- There are no C APIs or data structures in this file.

## Control Flow
Kbuild reads this fragment while descending into the E-Switch directory. The include flag is applied to compilation units in the subdirectory, allowing includes such as `"mlx5_core.h"` or `"eswitch.h"` to resolve relative to the parent core directory.

## Dependencies
The file depends on Linux Kbuild variable semantics and the source tree layout where `drivers/net/ethernet/mellanox/mlx5/core` is the parent of `core/esw`.

## Integration Points
All E-Switch C files under this build scope can include headers from `core/` without spelling parent-relative paths. The ACL files in `core/esw/acl/` rely on this include path for shared mlx5 core and E-Switch headers.

## Risks
- Moving the directory or changing include layout without updating this flag can break E-Switch compilation.
- Because this is a broad subdirectory flag, include-name collisions with local headers must be considered when adding new files.

## Test/Build Signals
The signal is compile-only: mlx5 E-Switch sources should build with parent-directory headers found. A missing or incorrect flag would surface as header include failures in files under `core/esw`.
