# Research: sources/linux/tools/testing/shared/linux/cleanup.h

## Purpose
Forwards userspace test builds to the kernel cleanup helper header.

## Important APIs/Data Structures
Includes `../../../../include/linux/cleanup.h` directly.

## Control Flow
Acts as a pass-through so code including `<linux/cleanup.h>` resolves to the real kernel helper definitions.

## Dependencies
Depends on the relative kernel include tree and any prerequisite compiler cleanup-attribute support.

## Integration Points
Keeps shared tests aligned with kernel cleanup macros instead of duplicating them.

## Risks
Kernel header dependency changes can require additional userspace shims.

## Test/Build Signals
Build success of consumers using cleanup helpers is the signal.
