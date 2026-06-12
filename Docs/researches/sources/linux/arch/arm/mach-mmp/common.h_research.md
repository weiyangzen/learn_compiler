# Research: sources/linux/arch/arm/mach-mmp/common.h

## Purpose
This header provides declarations shared across the `mach-mmp` machine files. Its role is to make platform-local APIs and constants visible to the C and assembly implementation files in this subset.

## Important APIs/Data Structures
- External APIs surfaced by includes: `<linux/reboot.h>`

## Control Flow
There is no direct runtime flow in this header. Runtime behavior appears when other machine files include these macros or prototypes and then use them to access registers, branch to helpers, or share data contracts.

## Dependencies
Direct dependencies visible in this file include `<linux/reboot.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
Its integration point is mainly as a local include or compilation unit for the surrounding machine directory.

## Risks
Because the file defines shared constants and declarations, the main risks are stale register offsets, mismatched macro semantics between C and assembly users, and hidden coupling that propagates breakage across multiple machine files.

## Test/Build Signals
- No self-tests are defined in the file; validation depends on successful compile, link, and platform boot behavior on matching hardware
