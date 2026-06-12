# Research: sources/linux/arch/sh/include/mach-dreamcast/mach/sysasic.h

## Purpose
Declares board- or platform-specific SH hardware metadata such as IRQ numbers, GPIO selections, ROM-image helpers, FPGA register maps, or low-level setup entry points used by board support code.

## Important APIs/Data Structures
- Macro `#define HW_EVENT_IRQ_BASE  (48 + 16)`.
- Macro `#define HW_EVENT_VSYNC     (HW_EVENT_IRQ_BASE +  5) /* VSync */`.
- Macro `#define HW_EVENT_MAPLE_DMA (HW_EVENT_IRQ_BASE + 12) /* Maple DMA complete */`.
- Macro `#define HW_EVENT_GDROM_DMA (HW_EVENT_IRQ_BASE + 14) /* GD-ROM DMA complete */`.
- Macro `#define HW_EVENT_G2_DMA    (HW_EVENT_IRQ_BASE + 15) /* G2 DMA complete */`.
- Prototype or external symbol `extern int systemasic_irq_demux(int);`.
- Prototype or external symbol `extern void systemasic_irq_init(void);`.

## Control Flow
The header is mostly static metadata. Runtime users read these constants or tiny inlines and apply them from neighboring SH initialization, interrupt, clock, or boot code.

## Dependencies
- Includes <asm/irq.h>
- Board support files under `arch/sh/boards` consume these constants and declarations.

## Integration Points
- Declares cross-file symbols that board or CPU setup code must define.

## Risks
The main risk is silent drift between these low-level constants and the code or hardware they describe; failures often appear as misconfigured devices rather than obvious compile errors.

## Test/Build Signals
- These headers are validated indirectly when the SH board or CPU support that includes them builds and the referenced hardware paths function.
