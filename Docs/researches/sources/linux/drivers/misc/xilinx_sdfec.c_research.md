# Research: sources/linux/drivers/misc/xilinx_sdfec.c

## Purpose
Implements the Xilinx SD-FEC16 platform driver. It exposes each hardware instance as a misc character device named `xsdfecN`, lets userspace configure LDPC or turbo FEC parameters through ioctls, controls AXI stream formatting and bypass/order mode, starts and stops the core, and reports interrupt/ECC error state through polling and status/statistics ioctls.

## Important APIs/Data Structures
- `struct xsdfec_dev` owns the miscdevice, mapped register base, parsed `struct xsdfec_config`, clocks, waitqueue, interrupt flags, state, and error counters.
- `struct xsdfec_clks` tracks the core, AXI-Lite, stream, control, and status clocks needed by the IP.
- `xsdfec_dev_ioctl()` dispatches the UAPI operations from `<uapi/misc/xilinx_sdfec.h>`.
- LDPC programming helpers such as `xsdfec_reg0_write()`, `xsdfec_reg1_write()`, `xsdfec_reg2_write()`, `xsdfec_reg3_write()`, and `xsdfec_table_write()` validate user parameters before writing code tables.
- `xsdfec_irq_thread()` updates state and statistics after ISR/ECC events.

## Control Flow
`xsdfec_probe()` allocates state, enables clocks, maps registers, optionally requests the platform IRQ, parses device-tree FEC and AXI stream properties, allocates an ID, and registers the miscdevice. Userspace opens the misc node and drives behavior through ioctls. Configuration ioctls copy user structures, validate fields, and write registers or tables only when the current state permits it. `XSDFEC_START_DEV` configures AXI streams, enables interrupts if requested, and sets the core active; stop disables activity. Interrupt handling masks interrupts, reads and clears ISR/ECC registers, accumulates correctable/uncorrectable/error counts under a spinlock, updates state to `XSDFEC_NEEDS_RESET` or `XSDFEC_PL_RECONFIGURE` when needed, wakes poll waiters, and unmasks interrupts.

## Dependencies
Uses platform device probing, OF properties, miscdevice, `io{read,write}32`, clocks, threaded IRQs, waitqueues, poll, user-copy helpers, page pinning/highmem for table writes, IDA allocation, and the Xilinx SD-FEC UAPI header.

## Integration Points
Matches device tree compatible `xlnx,sd-fec-1.1`. The miscdevice is the userspace integration point, while device-tree properties define the initial FEC code and stream widths. It participates in kernel polling through `xsdfec_poll()` and in platform resource management through devm allocation and clock APIs.

## Risks
The ioctl surface is broad and writes hardware registers directly after validation, so UAPI validation must stay aligned with the IP register layout. Interrupt state and statistics rely on spinlock-protected flags that are also cleared by ioctl reads. Clock initialization treats several optional clocks as nullable but still calls `clk_prepare_enable()`/disable helpers on the resulting pointers, so clock provider behavior matters. Table programming pins user pages and must avoid partial or out-of-range table writes.

## Test/Build Signals
Build requires `CONFIG_MISC_DEVICES`, platform/OF support, clock APIs, and the Xilinx UAPI header. Runtime signals include successful probe with `/dev/xsdfecN`, valid parsing of `xlnx,sdfec-code` and stream properties, `XSDFEC_GET_CONFIG` matching registers, successful LDPC/turbo programming, poll wakeups after injected ISR/ECC events, and clean miscdevice removal with clocks disabled.
