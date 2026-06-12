# Research: sources/linux/drivers/staging/media/ipu7/ipu7-buttress-regs.h

## Purpose
Defines IPU7 buttress, power bridge, boot, IPC, security, power, timestamp, PHY, and interrupt register offsets and bitfields.

## Important APIs/Data Structures
Register macros cover IRQ status/mask/enable/clear, TSC/PB timestamp, IS/PS workpoint requests, power status, D2D, UCX control/start, CSE and driver firmware control, secure access windows, boot params, memory error registers, access-blocker logs, IPC doorbells/data/CSR, and PB error logs. Bitfields define buttress IRQ bits, IPC command/response values, security status, frequency ratio masks, power state masks, D2D, NDE, UCX, PHY offsets, and PB BAR registers.

## Control Flow
No executable flow exists. These constants drive all read/write/poll operations in buttress, boot, CSI PHY, and related IPU7 implementation files.

## Dependencies
Relies on generic bit macros such as `BIT()`, `GENMASK()`, and field preparation in users.

## Integration Points
`ipu7-buttress.c` uses most power, IRQ, IPC, security, timestamp, and PB constants. `ipu7-boot.c` uses boot params and UCX control registers. `ipu7-isys-csi-phy.c` uses PHY offset macros.

## Risks
Register definitions are hardware contracts. The macro `BUTTRESS_REG_PS_AB_REGION_MAX_ADDRESS0` references `i` without taking it as a macro parameter, which is a latent compile/use bug if referenced.

## Test/Build Signals
Compilation catches undefined bit macros only through consumers. Runtime signals include correct interrupt clearing, power transitions, firmware boot register exchange, CSE IPC, and PHY programming.
