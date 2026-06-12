# Research: sources/linux/drivers/gpu/drm/nouveau/nvkm/subdev/gsp/rm/r570/nvrm/fbsr.h

## Purpose
Defines the R570 firmware ABI for framebuffer save/restore memory list registration used by GSP-managed suspend and resume.

## Important APIs/Data Structures
Provides the FBSR allocation/control parameter structures and command identifiers needed by the R570 FBSR path. The definitions describe memory-list entries passed between Nouveau and RM.

## Control Flow
There is no executable flow. FBSR code creates the ABI payload, RM consumes it during suspend preparation, and resume code reuses the registered memory metadata.

## Dependencies
Depends on `nvrm/nvtypes.h` and on common R535/R570 RM code that allocates memory handles for save/restore lists.

## Integration Points
Used by R570 or shared FBSR helpers reachable through `r535_fbsr_resume` and `r535_fbsr_memlist` declarations in RM headers.

## Risks
Suspend/resume is sensitive to address, size, and target mismatches. An ABI mismatch can preserve the wrong memory ranges or fail restoration after power transitions.

## Test/Build Signals
Build validation is inclusion by FBSR implementation files. Runtime signals are clean suspend/resume with preserved video memory and no RM FBSR RPC failures.
