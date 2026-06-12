# Research: sources/linux/drivers/dma/amd/qdma/Makefile

## Purpose
This file defines the composite object for the AMD QDMA driver subtree.

## Important APIs/Data Structures
- Final object: `amd-qdma.o`
- Composite members:
  - `qdma.o`
  - `qdma-comm-regs.o`

## Control Flow
- When `CONFIG_AMD_QDMA` is enabled, Kbuild links `amd-qdma.o` from the listed component objects.
- `qdma-comm-regs.o` contributes shared register layout data rather than transport glue.

## Dependencies
- `CONFIG_AMD_QDMA` from AMD Kconfig.
- The existence of `qdma.o`, which is not part of this work item but is referenced here.

## Integration Points
- `qdma-comm-regs.c` is explicitly tied into the final driver through this makefile.

## Risks
- The makefile is simple, but it hard-codes the expectation that `qdma.o` and `qdma-comm-regs.o` together form the complete driver.

## Test/Build Signals
- Build output for `amd-qdma.o` is the main signal.
- Missing `qdma.o` or symbol drift would fail link-time composition.
