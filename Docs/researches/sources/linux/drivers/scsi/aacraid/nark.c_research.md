# Research: sources/linux/drivers/scsi/aacraid/nark.c

## Purpose

`nark.c` provides the hardware interface shim for NEMER/ARK split-BAR AAC controllers. It supplies the BAR mapping routine and then delegates initialization and communication behavior to the RX miniport.

## Important APIs and Data Structures

- `aac_nark_init(struct aac_dev *dev)` installs NARK-specific adapter operations and calls `_aac_rx_init`.
- `aac_nark_ioremap(struct aac_dev *dev, u32 size)` maps and unmaps the split register layout.
- It uses `struct aac_dev`, `dev->regs.rx`, `dev->base`, `dev->base_start`, `dev->IndexRegs`, `struct rx_registers`, and the shared adapter operation table `dev->a_ops`.

## Control Flow

On initialization, `aac_nark_init` sets `dev->a_ops.adapter_ioremap` to `aac_nark_ioremap` and `adapter_comm` to `aac_rx_select_comm`, then calls `_aac_rx_init`. When `_aac_rx_init` requests mapping, `aac_nark_ioremap` maps the RX register block from a split address composed from PCI BAR0 and BAR1, maps the main base window from BAR2, and points `dev->IndexRegs` into the RX register view available through `dev->base`. When called with size zero, it unmaps both `dev->regs.rx` and `dev->base`.

## Dependencies

This file depends on PCI resource APIs, `ioremap`/`iounmap`, SCSI host declarations, and `aacraid.h`. It specifically depends on `_aac_rx_init` and `aac_rx_select_comm` from `rx.c`, plus the RX register definitions declared in the shared header.

## Integration Points

- `linit.c` selects `aac_nark_init` for the Adaptec NEMER/ARK catch-all driver identity.
- The RX shared initialization path calls this file's ioremap callback while setting up interrupts, queue communication, health checks, and adapter start.
- All later command delivery, interrupt handling, reset, and health behavior comes from `rx.c`; this file only adapts the register mapping layout.

## Risks

- The split BAR address calculation for `dev->regs.rx` combines BAR0 and BAR1 into a 64-bit address; incorrect resource assumptions would map the wrong register block.
- Cleanup must unmap both register mappings and null the pointers, or later reset/error recovery can reuse stale mappings.
- Because this wrapper reuses RX logic, any NEMER/ARK-specific register differences beyond mapping must be represented in shared RX register definitions or they will be missed.

## Test and Build Signals

Build signals are successful linkage against `_aac_rx_init` and `aac_rx_select_comm` and valid RX register type definitions. Runtime signals include successful probe on NEMER/ARK PCI IDs, valid BAR0/BAR1/BAR2 resources, successful `_aac_rx_init`, working interrupts through the RX path, clean `adapter_ioremap(dev, 0)` during remove/reset, and no NULL `IndexRegs` access during adapter start.
