# Research: sources/linux/arch/sh/include/mach-kfr2r09/mach/romimage.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- The file is intentionally small and mostly forwards another ABI or board header.

## Control Flow
The header has a split role. In assembler mode it either injects board-specific boot instructions or intentionally does nothing; in C mode it exposes `mmcif_update_progress()` so early boot code can optionally report progress without pulling in a full driver stack.

## Dependencies
- Includes <asm/romimage-macros.h>
- Includes <mach/partner-jet-setup.txt>
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Participates directly in early ROM-image bootstrap and optional MMCIF progress indication.

## Risks
These definitions affect the earliest boot stages, where diagnostics are limited and mistakes are usually fatal.

## Test/Build Signals
- Booting the matching board image without early hangs is the direct runtime signal.
