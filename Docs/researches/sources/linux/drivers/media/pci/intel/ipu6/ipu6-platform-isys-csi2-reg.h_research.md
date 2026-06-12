# Research: sources/linux/drivers/media/pci/intel/ipu6/ipu6-platform-isys-csi2-reg.h

## Purpose
This header defines IPU6 ISYS CSI-2 receiver and CSI hub register offsets, IRQ layouts, error masks, and port/SIP control constants.

## Important APIs/Data Structures
It defines `CSI_REG_PORT_BASE(id)`, per-port general-purpose registers, IRQ block offsets, CSI RX error masks, FS/FE VC interrupt bit macros, PPI2CSI and CSI_FE control registers/enums, CSI hub access-port macros, top-level IRQ controller offsets for IPU6 and IPU6V6/MTL, and JSL/IPU6SE SIP/port timing registers.

## Control Flow
CSI-2 code uses these constants to reset and configure ports, enable PPI-to-CSI and CSI front-end blocks, select sensor input paths, enable/clear IRQs, identify frame-start and frame-end per virtual channel, and expose firmware/driver hub access ports.

## Dependencies
The header depends on `linux/bits.h` for bit and mask helpers.

## Integration Points
`ipu6-isys.c` uses top-level CSI IRQ offsets and `IPU6_ISYS_UNISPART_IRQ_CSI2()` when initializing hardware and dispatching CSI interrupts. Platform initialization in `ipu6.c` selects IPU6 versus IPU6V6 register offset families by hardware version.

## Risks
The header contains multiple hardware generations with different top-level IRQ offsets. A mismatched offset family can cause missing interrupts or writes to unintended registers. The FS/FE virtual-channel macros assume the hardware's two-bit-per-VC IRQ encoding.

## Test/Build Signals
Build signals are macro availability for CSI-2 and ISYS files. Runtime signals include receiver reset/configuration success, IRQ status bits clearing correctly, SOF/EOF events matching sensor frames, and no receiver error storms.
