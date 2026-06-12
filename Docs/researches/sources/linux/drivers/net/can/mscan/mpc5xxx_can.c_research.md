# Research: sources/linux/drivers/net/can/mscan/mpc5xxx_can.c

## Purpose
`mpc5xxx_can.c` is the platform/OF glue for Freescale MPC5200 and MPC5121 onboard MSCAN controllers. It maps device-tree resources, determines the CAN clock source/rate, allocates the generic MSCAN netdevice, and registers the platform driver.

## Important APIs/data structures
`struct mpc5xxx_can_data` describes SoC variant type plus clock get/put callbacks. The OF table maps `fsl,mpc5200-mscan` and `fsl,mpc5121-mscan` to variant data. Clock helpers include MPC52xx CDM register inspection and MPC512x clock-tree selection for `ip`, `sys`, `ref`, or auto mode. The driver uses generic helpers from `mscan.c`: `alloc_mscandev()`, `register_mscandev()`, and `unregister_mscandev()`.

## Control flow
Probe matches variant data, maps the controller registers from the OF node, maps the IRQ, allocates an MSCAN netdevice, stores the base/IRQ/type, reads optional `fsl,mscan-clock-source`, computes the CAN clock and CANCTL1 clock-source bit, then calls `register_mscandev()`. Remove unregisters the MSCAN device, releases variant clocks, unmaps registers, disposes the IRQ mapping, and frees the netdevice. Optional PM saves the register block on suspend and restores control, bittiming, filters, buffers, and interrupt registers on resume.

## Dependencies
This file depends on PowerPC platform headers, OF address/IRQ/platform helpers, Freescale SoC clock helpers, Linux clk API, and `mscan.h`. Some clock code is compiled only with `CONFIG_PPC_MPC52xx` or `CONFIG_PPC_MPC512x`.

## Integration points
It integrates the generic MSCAN core with device tree and SoC clocks. `register_mscandev()` performs controller setup and CAN netdevice registration after this file has supplied register base, IRQ, type, and clock frequency.

## Risks
Clock selection is the main probe risk: invalid or unavailable clock sources return zero and abort registration. MPC5200 Rev. A has a hardware limitation that forces bus clock. MPC512x enables the IPG clock during clock discovery and releases it through the variant `put_clock` hook. The PM implementation uses a single static `saved_regs`, which is risky if multiple devices suspend concurrently.

## Test/build signals
Build should cover MPC52xx and MPC512x configs. Runtime signs are probe logs showing base, IRQ, and clock frequency; successful CAN netdevice registration; correct bitrate calculation from the selected clock; removal without leaked IRQ mappings; and suspend/resume preserving filters and bittiming.
