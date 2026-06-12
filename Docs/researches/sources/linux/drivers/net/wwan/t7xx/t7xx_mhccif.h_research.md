# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_mhccif.h

## Purpose
This header declares the MHCCIF software interrupt interface for t7xx and defines the subset of device-to-host interrupts that should be routed into modem/FSM handling.

## Important APIs/data structures
`D2H_SW_INT_MASK` combines modem exception, exception completion, port enumeration, and async handshake bits. Exported helpers cover mask set/clear/get, initialization, status read, and host-to-device software interrupt trigger.

## Control flow
The header supplies the interrupt mask used by `t7xx_mhccif.c` and `t7xx_modem_ops.c`. Implementations read status, filter it through `D2H_SW_INT_MASK`, and trigger FSM actions or PM completions.

## Dependencies
It includes Linux types plus `t7xx_pci.h` and `t7xx_reg.h`, tying the API to `struct t7xx_pci_dev` and the hardware interrupt bit definitions.

## Integration points
The PCI probe path calls `t7xx_mhccif_init`; modem operations call mask and trigger helpers; MHCCIF IRQ handling calls into the modem ISR; PCI runtime PM uses MHCCIF completions for sleep/resume signaling.

## Risks
The mask is policy, not just a constant: adding or removing bits changes which interrupts drive the FSM. Header users depend on stable prototypes and the same bit names from `t7xx_reg.h`.

## Test/build signals
Compilation validates the API contract. Runtime validation includes correct masking during FSM pre-start/start/ready transitions and reliable handling of exception and handshake interrupts.
