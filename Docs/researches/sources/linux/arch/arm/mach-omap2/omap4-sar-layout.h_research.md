# Research: sources/linux/arch/arm/mach-omap2/omap4-sar-layout.h

## Purpose
Defines the scratchpad/SAR RAM layout used by OMAP4/OMAP5 low-power, wakeupgen, and cache code to save and restore context across deep idle or power-loss transitions.

## Important APIs/Data Structures
- Bank offsets `SAR_BANK1_OFFSET` through `SAR_BANK4_OFFSET`.
- Scratchpad offsets for SCU state, device type, L2 cache context, and CPU wakeup non-secure physical addresses.
- Wakeupgen save/restore offsets for OMAP4 and OMAP5 variants.
- Backup-status and secure-RAM bookkeeping offsets.

## Control Flow
Header only. Consumers write specific values into the defined offsets before suspend/hotplug and read them back during bring-up or restore.

## Dependencies
- None in-file; relies on callers mapping SAR RAM base correctly via `omap4-common.c`.

## Integration Points
- `omap-mpuss-lowpower.c` uses CPU wakeup, SCU, and L2 offsets.
- `omap-wakeupgen.c` uses wakeupgen and backup-status offsets.
- `io.c` and `omap4-common.c` ensure the base mapping exists before these offsets are used.

## Risks
- This header is a firmware/ROM ABI contract as much as a kernel one; offset changes would break resume semantics even if the kernel compiled.
- OMAP4 and OMAP5 use different offset sets in the same namespace, so family checks in consumers must remain correct.

## Test/Build Signals
- Header-only; indirect validation comes from successful suspend/resume, CPU1 wakeup, and context save/restore on supported hardware.
