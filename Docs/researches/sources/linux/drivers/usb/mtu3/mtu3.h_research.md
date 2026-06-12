# Research: sources/linux/drivers/usb/mtu3/mtu3.h

## Purpose
This header defines the main data model, constants, register-offset helpers, and cross-file function prototypes for the MediaTek MTU3 USB controller driver.

## Important APIs and Data Structures
Key structures are `struct ssusb_mtk` for platform-wide IP state, `struct mtu3` for gadget/device state, `struct mtu3_ep` for endpoint state, `struct mtu3_request` for gadget requests, `struct qmu_gpd` and `struct mtu3_gpd_ring` for QMU DMA descriptors, `struct otg_switch_mtk` for role switching, and `struct mtu3_fifo_info` for FIFO allocation. Inline helpers convert gadget/request/endpoint containers and wrap register reads/writes.

## Control Flow
Implementation files include this header to share endpoint numbering, FIFO layout, QMU ring handling, EP0 state, DR force modes, and exported helpers. The register helper macros compute per-endpoint CSR and QMU offsets from endpoint numbers.

## Dependencies
The header depends on Linux clocks, devices, DMA pools, extcon, interrupts, OF, PHYs, regulators, USB gadget/core headers, role-switch support, and sibling headers `mtu3_hw_regs.h` and `mtu3_qmu.h`.

## Integration Points
`mtu3_plat.c` owns `ssusb_mtk`; `mtu3_core.c` allocates and initializes `mtu3`; `mtu3_gadget.c` and `mtu3_gadget_ep0.c` consume endpoint/request structures; `mtu3_host.c` and `mtu3_dr.c` use `ssusb_mtk` and role-switch fields.

## Risks
This header encodes hardware ABI details such as FIFO unit size, QMU descriptor layout, endpoint flags, and Gen2-compatible register packing. Any mismatch with hardware or QMU helpers can corrupt DMA descriptors or endpoint configuration.

## Test and Build Signals
Build signals include all MTU3 objects compiling with consistent structure layouts and prototypes. Runtime signals include correct endpoint enumeration, FIFO allocation limits, QMU ring operation, role switching, and register access through the inline helpers.
