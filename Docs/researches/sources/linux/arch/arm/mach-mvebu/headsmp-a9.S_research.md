# Research: sources/linux/arch/arm/mach-mvebu/headsmp-a9.S

## Purpose
This assembly file implements low-level `mach-mvebu` machine support that cannot be expressed safely in generic C code, typically CPU bring-up, suspend/resume, or fast interrupt entry paths. It is invoked indirectly by higher-level ARM machine code rather than serving as a standalone entry point.

## Important APIs/Data Structures
- Key local interfaces: functions `ARM_BE8()`; registration/entry hooks `ENTRY(mvebu_cortex_a9_secondary_startup)`
- External APIs surfaced by includes: `<linux/linkage.h>`, `<asm/assembler.h>`

## Control Flow
Primary assembly entry labels are `ENTRY(mvebu_cortex_a9_secondary_startup)`. these routines run in a tightly ordered register-level sequence with no higher-level scheduler involvement.

## Dependencies
Direct dependencies visible in this file include `<linux/linkage.h>`, `<asm/assembler.h>`. These tie the machine code to ARM arch hooks, OF/device-tree helpers, MMIO accessors, and subsystem-specific helpers.

## Integration Points
It integrates with the ARM machine layer through `ENTRY(mvebu_cortex_a9_secondary_startup)`.

## Risks
This file is high risk because it operates below normal kernel safety nets: calling conventions, cache/TLB state, boot mode assumptions, and exact register sequencing all have to stay aligned with the matching C-side caller and hardware definition.

## Test/Build Signals
- Boot/runtime signal: registration hooks in this file must be reachable during ARM machine discovery or SMP/timer setup
- Validation is mostly boot-path based because these routines are exercised only on the relevant suspend, FIQ, or secondary-startup paths
