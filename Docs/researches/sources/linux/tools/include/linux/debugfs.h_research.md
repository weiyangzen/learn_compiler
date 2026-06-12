# Research: sources/linux/tools/include/linux/debugfs.h

## Purpose
Empty compatibility header for debugfs includes in tools builds.

## Important APIs/data structures
No local definitions.

## Control flow
Only include guards.

## Dependencies
None.

## Integration points
Allows kernel-derived code to include `<linux/debugfs.h>` when debugfs functionality is not used in the tools subset.

## Risks
Any code requiring debugfs APIs will fail later because this shim provides none.

## Test/build signals
Compile-only include resolution is the relevant signal.
