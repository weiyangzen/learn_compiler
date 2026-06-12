# Research: sources/linux/arch/powerpc/kernel/swsusp_64.c

## Purpose
Supplies the PPC64 post-copyback hook used by hibernation resume to restore IOMMU state and refresh watchdog progress after the low-level memory image has been copied back.

## Important APIs/data structures
- `do_after_copyback()`: PPC64 resume hook called from assembly.

## Control flow
- Restores IOMMU mappings with `iommu_restore()`.
- Touches the softlockup watchdog.
- Executes a full memory barrier before returning to the assembly resume path.

## Dependencies
- IOMMU resume support from `asm/iommu.h`.
- Watchdog and interrupt infrastructure.

## Integration points
- Called from `swsusp_asm64.S` after the resume image has been copied back and key CPU state has been restored, but before final completion of the resume path.

## Risks
- Small hook, but ordering matters: restoring DMA translation too late could break resumed devices, and omission of the barrier could expose stale state to subsequent resume steps.

## Test/build signals
- Build signals:
  tiny PPC64-only helper.
- Useful validation:
  resume on systems with active IOMMU mappings and watchdog-enabled kernels.
