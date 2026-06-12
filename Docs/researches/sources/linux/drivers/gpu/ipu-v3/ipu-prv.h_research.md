# Research: sources/linux/drivers/gpu/ipu-v3/ipu-prv.h

## Purpose
This private IPU v3 header centralizes internal register offsets, bit masks, core state, and subsystem init/exit prototypes for the i.MX IPU driver. It is the shared contract between the IPU core and child blocks such as CSI, IC, VDI, SMFC, DC, DI, DMFC, CPMEM, PRE, and PRG.

## Important APIs and Data Structures
`struct ipu_soc` is the main aggregate object: it stores the device, IPU type, locks, channel list, common/IDMAC MMIO bases, clock, IRQ domain, and pointers to each sub-block private state. `struct ipuv3_channel` records an IDMAC channel number, parent IPU, and list linkage. Register macros define common IPU and IDMAC offsets, flow-control bit fields, module enable bits in `enum ipu_modules`, interrupt register layout, and channel buffer/ready/busy selectors. Inline helpers `ipu_idmac_read()` and `ipu_idmac_write()` wrap IDMAC MMIO access.

## Control Flow
The header does not execute logic directly, but it defines the initialization and teardown sequence the IPU core uses: each submodule exposes an `ipu_*_init()` and `ipu_*_exit()` pair, receives mapped base offsets and clocks as needed, and stores private state back into `struct ipu_soc`. Runtime code uses `ipu_module_enable()` and `ipu_module_disable()` with `IPU_CONF_*` masks to gate hardware blocks and shared inline helpers for IDMAC register access.

## Dependencies
It depends on Linux kernel device, clock, IO, type, platform-device, and irq-domain style infrastructure, plus public IPU/V4L2-facing definitions from `<video/imx-ipu-v3.h>`. The prototypes couple this file to the rest of the IPU driver tree, while PRE/PRG platform driver declarations integrate with platform-driver registration.

## Integration Points
Sub-block implementations include this header to share `struct ipu_soc`, register constants, module masks, and init/exit declarations. External users generally interact through public IPU APIs, while this file supports the private glue used by probe, runtime module gating, channel management, and hardware register programming.

## Risks
Register offsets and bit masks are hardware contracts; mistakes can route data through the wrong pipeline, enable the wrong module, or corrupt IDMAC state. `struct ipu_soc` is a shared mutable object across multiple sub-blocks, so locking discipline around `lock` and `channel_lock` is important. The header exposes many subsystem internals, which increases coupling and makes refactors prone to cross-file breakage.

## Test/Build Signals
Build coverage comes from compiling all IPU submodules that include this header. Runtime signals include successful IPU probe, submodule init success, correct MMIO mapping, clean module enable/disable, and absence of IRQ/channel errors under capture, display, deinterlace, and memory-to-memory workloads.
