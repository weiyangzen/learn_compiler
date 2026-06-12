# Research: sources/linux/drivers/net/ethernet/mellanox/mlx5/core/steering/hws/Makefile

## Purpose
This Makefile fragment adds the HWS steering parent directory to the include search path for HWS sources.

## Important APIs/Data Structures
It sets `subdir-ccflags-y += -I$(src)/..`. There are no runtime APIs or data structures.

## Control Flow
There is no runtime control flow. Kbuild applies the flag while compiling files in the HWS directory.

## Dependencies
It depends on kbuild and the relative placement of HWS sources and steering headers.

## Integration Points
HWS files such as `action.c` can include local steering headers through the parent include path.

## Risks
Changing the directory hierarchy can break includes. The broad parent include path can also mask missing explicit include dependencies.

## Test/Build Signals
Successful compilation of HWS steering objects is the relevant signal; missing or ambiguous header errors point to this file's include-path role.
