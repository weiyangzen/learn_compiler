# Research: sources/linux/drivers/net/ethernet/brocade/bna/bfi_reg.h

## Purpose

`bfi_reg.h` is the CT/CT2 ASIC register and bit-definition map used by the BNA/BFA driver. It provides BAR-relative offsets and masks for interrupts, PLLs, semaphores, mailbox registers, PSS memory, CT2 app/CPQ blocks, firmware state aliases, and queue interrupt bits.

## Important APIs/Data Structures

The file contains macro definitions rather than functions. Major groups include host function interrupt status/mask registers, host page registers, LCLK/SCLK PLL controls, semaphore registers, host/LPU command and mailbox registers, PSS control/error/GPIO registers, CT personality fields, operation mode and halt registers, CT2 app/CPQ register offsets, CT2 PLL/NFC/MAC reset bits, IOC heartbeat/state aliases, interrupt masks for CT and CT2, and PSS shared-memory page helpers.

## Control Flow

No control flow is implemented here. The macros are consumed by code that computes MMIO addresses and performs read/modify/write sequences. `bfa_ioc_ct.c` uses these definitions during register init, port mapping, interrupt mode selection, firmware failure notification, ownership reset, and PLL/NFC bring-up. `bna_hw_defs.h` uses interrupt masks and register offsets to initialize `struct bna` register pointers and interrupt bit masks.

## Dependencies

The header is standalone in this subset. Consumers require Linux MMIO helpers and PCI/device context to add these offsets to BAR mappings. Several macros are paired with `bfi.h` IOC state values and with BNA interrupt macros in `bna_hw_defs.h`.

## Integration Points

`bfa_ioc_ct.c` is the heaviest consumer, especially for CT/CT2 register mapping and PLL initialization. `bna_hw_defs.h` wraps the interrupt register and bit definitions into BNA-specific helpers. The firmware state aliases (`BFA_IOC0_STATE_REG`, `CT2_BFA_IOC0_STATE_REG`, etc.) bridge the generic IOC state machine with physical semaphore-info registers.

## Risks

Register offsets and masks are hardware ABI. A wrong value can mask interrupts, acknowledge the wrong event, reset a MAC, or corrupt shared semaphore state. Some names are reused across CT and CT2 with different offsets. Interrupt bit masks differ between CT and CT2, so selecting the wrong device path can make mailbox or error handling fail.

## Test/Build Signals

Build signals include all CT/CT2 macros resolving for `bfa_ioc_ct.c` and `bna_hw_defs.h`. Runtime signals include correct interrupt status/mask behavior, mailbox delivery, heartbeat/state register updates, CT2 PLL/NFC polling success, and stable multi-function semaphore use. Hardware smoke tests should cover both `PCI_DEVICE_ID_BROCADE_CT` and `BFA_PCI_DEVICE_ID_CT2`.
