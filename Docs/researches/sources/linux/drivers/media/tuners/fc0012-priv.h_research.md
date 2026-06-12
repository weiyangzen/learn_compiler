# Research: sources/linux/drivers/media/tuners/fc0012-priv.h

## Purpose
Defines the private state structure for the FC0012 tuner implementation.

## Important APIs/Data Structures
`struct fc0012_priv` stores the I2C adapter, immutable `struct fc0012_config *cfg`, and cached `frequency` and `bandwidth` values reported through tuner getters.

## Control Flow
There is no executable flow. `fc0012_attach` allocates and initializes this structure, `fc0012_set_params` updates cached tuning state, and release frees it through the frontend tuner private pointer.

## Dependencies
Depends on declarations from `fc0012.h` and I2C/DVB types included by the C file before this private header is used.

## Integration Points
Included only by `fc0012.c`, separating internal state from the public attach interface in `fc0012.h`.

## Risks
The config pointer is stored rather than copied, so caller-provided configuration must outlive the tuner instance. Cached values must be updated only after successful programming to avoid misleading getters.

## Test/Build Signals
Build validates the structure layout against all users in `fc0012.c`. Runtime signals include correct frequency and bandwidth values returned after tuning and no use-after-free when frontend release runs.
