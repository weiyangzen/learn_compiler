# Research: sources/linux/drivers/staging/media/ipu7/ipu7-platform-regs.h

## Purpose
This header defines shared IPU7 platform register offsets for ISYS/PSYS microcontroller control, firmware logging, firmware-to-host IRQs, local memory offsets, CSI port count, and PSYS subdomain power masks. It provides common constants used by ISYS, firmware, and MMU-adjacent platform code.

## Important APIs/Data Structures
- `IS_BASE`, `IS_UC_CTRL_BASE`, `PS_BASE`, and `PS_UC_CTRL_BASE` define subsystem control bases.
- `TO_SW_IRQ_*`, `ERR_IRQ_*`, and `TO_SW_IRQ_FW` describe firmware/hardware interrupt control registers and masks.
- `PRINTF_*` constants configure firmware printf/log output through trace or DDR.
- `IPU_ISYS_SPC_OFFSET`, `IPU_ISYS_DMEM_OFFSET`, `IPU7_PSYS_SPC_OFFSET`, and `IPU_PSYS_DMEM_OFFSET` locate local firmware memory areas.
- `IPU7_ISYS_CSI_PORT_NUM` declares the platform CSI port count.
- `enum ipu7_device_buttress_psys_domain_pos` and power masks define PSYS subdomain control bits for variants.

## Control Flow
This header has no control flow. Runtime code writes and reads the defined registers when enabling firmware IRQs, correcting printf configuration, programming local memory, and controlling PSYS domains.

## Dependencies
The header relies on `BIT()` being available through includers. It is otherwise standalone.

## Integration Points
`ipu7-isys.c` uses `IS_UC_CTRL_BASE`, `TO_SW_IRQ_*`, `IS_BASE`, and `PRINTF_AXI_CNTL` to enable and clear firmware-to-host interrupts and logging configuration. `ipu7-isys-queue.c` includes this header through stream setup context. MMU and firmware code use platform offsets to align subsystem memory/register programming.

## Risks
Wrong IRQ polarity/mask definitions can drop firmware responses or cause interrupt storms. Register offsets are shared by multiple subsystem drivers, so edits may affect ISYS and PSYS. Power-domain masks are variant-sensitive and must match buttress hardware behavior.

## Test/Build Signals
Build validates macro references from subsystem drivers. Runtime signals include firmware IRQ delivery, successful stream command completions, functioning firmware logging configuration, and correct PSYS/ISYS runtime power transitions.
