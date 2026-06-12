# Research: sources/linux/drivers/mailbox/arm_mhu.c

## Purpose
`arm_mhu.c` is the basic ARM Message Handling Unit mailbox controller driver. It exposes three hardware channels: low priority, high priority, and secure.

## Important APIs/Data Structures
`struct mhu_link` stores an IRQ and TX/RX register bases for one channel. `struct arm_mhu` stores the MMIO base, three links, three `mbox_chan`s, and the `mbox_controller`. `mhu_ops` implements `send_data`, `startup`, `shutdown`, and `last_tx_done`.

## Control Flow
Probe verifies the OF compatible `arm,mhu`, maps AMBA resources, assigns each channel's RX/TX register offsets and IRQ, initializes the mailbox controller for three channels, and registers it. Startup clears pending TX status and requests the channel IRQ. RX interrupt reads status, reports the status word to the mailbox client, clears the interrupt, and returns handled. Sending writes the client-provided u32 to `INTR_SET`.

## Dependencies
The driver depends on AMBA bus probing, OF compatibility, MMIO accessors, IRQ APIs, and the mailbox controller framework.

## Integration Points
Mailbox clients obtain channels from the registered controller and exchange 32-bit doorbell/status values. Kbuild includes this driver under `CONFIG_ARM_MHU` together with `arm_mhu_db.o`.

## Risks
`mhu_send_data()` assumes `data` points to a valid `u32`. Startup clears TX status rather than RX status, which matches this driver's model but should be verified against hardware usage. IRQs are requested per-channel and shared; missing or invalid AMBA IRQ entries would break receive paths.

## Test/Build Signals
Build requires `ARM_AMBA` and mailbox framework support. Runtime validation should show `ARM MHU Mailbox registered`, three channels, successful IRQ request on startup, `last_tx_done()` polling until status clears, and clients receiving the transmitted status bits.
