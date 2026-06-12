# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/Makefile

## Purpose
This Makefile fragment adds the parent mlx5 core directory to compiler include paths for steering sources.

## Important APIs/Data Structures
It sets `subdir-ccflags-y += -I$(src)/..`. There are no C APIs or data structures.

## Control Flow
There is no runtime control flow. During kernel build, kbuild appends the include flag for files in this directory and subdirectories that inherit it.

## Dependencies
It depends on kbuild variable semantics and the steering directory layout, where headers are referenced relative to the parent core directory.

## Integration Points
Steering C files can include core headers using paths resolved through `-I$(src)/..`. The HWS subdirectory has its own similar Makefile.

## Risks
If directory layout changes, this include path may point at the wrong parent. Because it is a broad include path, accidental inclusion of similarly named headers from the parent directory is possible.

## Test/Build Signals
The main signal is successful compilation of steering sources. Include-path failures will appear as missing header errors.
