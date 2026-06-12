# Research: sources/linux/arch/powerpc/sysdev/fsl_rmu.c

## Purpose
Implements Freescale RapidIO RMU support for message mailboxes, doorbells, and port-write handling on MPC85xx/MPC86xx parts. It is the glue between RapidIO core abstractions (`rio_mport`, inbound/outbound mailbox callbacks, doorbell lists) and the RMU MMIO/DMA programming model.

## Important APIs/Data Structures
Key entry points are `fsl_rio_pw_enable()`, `fsl_rio_port_write_init()`, `fsl_rio_doorbell_send()`, `fsl_open_outb_mbox()`, `fsl_open_inb_mbox()`, `fsl_add_inb_buffer()`, `fsl_get_inb_message()`, `fsl_rio_doorbell_init()`, and `fsl_rio_setup_rmu()`. Core private structures are `struct fsl_rmu`, `struct rio_msg_regs`, `struct rio_dbell_regs`, `struct rio_pw_regs`, `struct rio_msg_tx_ring`, and `struct rio_msg_rx_ring`.

## Control Flow
Initialization starts in `fsl_rio_setup_rmu()`, which allocates `struct fsl_rmu`, resolves the RMU register window from DT, maps TX/RX interrupts, and publishes mailbox/doorbell resources on the `rio_mport`. Runtime setup then happens per facility: mailbox open paths allocate coherent rings, program dequeue/enqueue pointers, request IRQs, and enable the corresponding unit; `fsl_rio_port_write_init()` allocates a DMA message buffer, requests the port-write IRQ, and schedules deferred processing through `fsl_pw_dpc()`. Interrupt handlers are split by function: TX completion/error, RX queue indication/error, doorbell delivery, and port-write/error handling. The port-write IRQ handler only snapshots data into a FIFO and schedules work; the workqueue callback hands decoded messages to `rio_inb_pwrite_handler()`.

## Dependencies
Depends on DMA APIs, OF address/IRQ helpers, generic IRQ registration, `kfifo`, workqueues, and the local RapidIO support in `fsl_rio.h`. It also relies on globals and helper types defined outside this file, such as RMU/RIO window bases and the Freescale-specific doorbell/port-write wrapper objects.

## Integration Points
The main integration surface is the `rio_mport`: outbound and inbound mailbox callbacks are triggered through `port->outb_msg[0].mcback` and `port->inb_msg[0].mcback`, doorbells are dispatched by walking `mport->dbells`, and port-write payloads are forwarded into the RapidIO core. `fsl_rio_setup_rmu()` also stores the RMU handle into the Freescale-private `mport->priv`.

## Risks
The file has heavy implicit coupling to external global state (`rio_regs_win`, `rmu_regs_win`, global doorbell/port-write objects), so correctness depends on broader platform setup. Error recovery is intentionally weak: `msg_unit_error_handler()` mostly clears status bits, and several paths only log problems before continuing. Buffer/ring sizing is constrained to powers of two, and teardown paths are asymmetric, so partial-init failures and missed cleanups are easy places for regressions.

## Test/Build Signals
There are no self-tests in the file. Build confidence comes mainly from successful compilation in RapidIO-enabled PowerPC configurations and runtime probe success when DT supplies RMU registers and IRQs.
