# Research: sources/linux/drivers/mailbox/imx-mailbox.c

## Purpose
This driver implements NXP i.MX Message Unit mailbox support across several MU variants. It provides register TX/RX, doorbell TX/RX, reset, SCU/S4-specific RPC, and SECO-style message paths through one shared mailbox controller implementation.

## Important APIs/Data Structures
- `struct imx_mu_priv` stores device state, MMIO base, runtime message buffer, register lock, mailbox controller, fixed channel array, per-channel metadata, variant config, clock, IRQs, suspend state, and TR/RR counts.
- `struct imx_mu_con_priv` stores channel index, type, IRQ name, mailbox channel pointer, and TX doorbell completion work.
- `struct imx_mu_dcfg` is the variant operation/config table with TX/RX/RXDB/init callbacks, register offsets, type flags, and suspend behavior.
- `imx_mu_ops` implements send, startup, and shutdown.
- OF translation helpers differ for generic, SCU/S4-specific, and SECO configurations.

## Control Flow
Probe maps registers, loads match data, obtains either named TX/RX IRQs or one shared IRQ, allocates the largest needed RPC buffer, enables the optional clock, discovers TX/RX register counts, detects side-B mode, runs the variant initializer, sets up the mailbox controller, registers it, populates child devices, and enables runtime PM. Generic init creates 24 channels from channel type and index; specific init creates smaller SCU/S4 channel sets. Startup resumes the device, initializes work for software-completed TX doorbells, or requests the proper IRQ and enables RX/RXDB interrupt bits. Send dispatches through the variant TX callback: generic paths write one word or ring a doorbell, specific paths stream multiword RPC messages with polling, and SECO paths combine header write, signaling, and waiting writes. The ISR identifies TX-ready, RX-ready, or doorbell-pending status and calls `mbox_chan_txdone()` or variant receive handlers. Shutdown disables interrupts, handles reset channels, frees IRQs, cancels work, and drops runtime PM references.

## Dependencies
The driver depends on platform MMIO, clocks, runtime PM, system sleep PM, OF match data, optional child population, mailbox controller APIs, workqueues, polling helpers, and i.MX firmware message headers.

## Integration Points
Supported compatibles include `fsl,imx6sx-mu`, `fsl,imx7ulp-mu`, `fsl,imx8ulp-mu`, `fsl,imx8ulp-mu-s4`, `fsl,imx93-mu-s4`, `fsl,imx95-*`, `fsl,imx8-mu-scu`, and `fsl,imx8-mu-seco`. Device tree mailbox cells select channel type and index. The driver also populates child devices below the MU node so firmware clients can bind to the mailbox.

## Risks
The variant matrix is large, so incorrect OF compatible data can route clients to the wrong message format. Multiword RPC paths rely on header size fields and polling timeouts. TX doorbell without hardware ACK fakes completion via workqueue. Runtime PM and noirq suspend restore logic must not clobber active communication. Several send paths dereference client payloads directly, so malformed or undersized messages can fail before hardware access.

## Test/Build Signals
Build should compile all variant tables, PM ops, and firmware message headers. Runtime tests should cover generic TX/RX/RXDB, TXDB_V2 ACK polling, SCU/S4 multiword messages, SECO timeout/error paths, runtime suspend/resume, noirq resume with active communication, and invalid mailbox cell rejection.
