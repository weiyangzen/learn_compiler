# Research: sources/linux/drivers/nvme/Makefile

## Purpose
The top-level NVMe Makefile descends into the common, host, and target NVMe subdirectories.

## Important APIs/Data Structures
- `obj-y += common/`, `host/`, and `target/` make each subdirectory participate in the kernel build.

## Control Flow
There is no runtime flow. Kbuild evaluates this file and delegates object selection to each subdirectory Makefile.

## Dependencies
It depends on Kbuild directory recursion and subordinate Makefiles.

## Integration Points
This file connects selected NVMe Kconfig symbols to actual compilation units in the three NVMe subtrees.

## Risks
Because all subdirectories are always visited, missing subdirectory Makefiles or invalid symbols inside them fail broad builds, even when many NVMe features are disabled.

## Test/Build Signals
Signals include `make drivers/nvme/`, allmodconfig, and minimal configs confirming that disabled NVMe objects are skipped by subordinate `obj-*` rules.
