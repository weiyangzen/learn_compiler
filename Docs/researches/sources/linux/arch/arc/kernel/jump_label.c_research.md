# Research: sources/linux/arch/arc/kernel/jump_label.c

## Purpose
Implements ARC static key instruction patching for jump labels.

## Important APIs/Data Structures
- The file is mostly build or ABI metadata rather than a function-heavy implementation unit.

## Control Flow
It generates either a middle-endian 32-bit NOP or a patched unconditional branch, verifies alignment so the atomic patch does not cross an L1 cache line, writes the instruction, and flushes I-cache. Optional self-tests validate branch encoding.

## Dependencies
- Includes: <linux/kernel.h>, <linux/jump_label.h>, "asm/cacheflush.h"

## Integration Points
Used by the generic jump-label/static-key framework on ARC.

## Risks
Instruction encoding and alignment are architecture-specific. A bad patch can turn a static key into random control flow.

## Test/Build Signals
Built when `CONFIG_JUMP_LABEL` is enabled; optional debug self-tests run at early init.
