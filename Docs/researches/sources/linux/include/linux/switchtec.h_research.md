# Research: sources/linux/include/linux/switchtec.h

## Purpose
This header defines register layouts, constants, and the main device structure for the Microsemi/Microchip Switchtec PCIe switch driver and its NTB/MRPC features.

## Important APIs/Data Structures
Important structures include `struct mrpc_regs`, `struct sw_event_regs`, generation-specific system and flash info register structures, `struct ntb_info_regs`, `struct part_cfg_regs`, `struct ntb_ctrl_regs`, `struct ntb_dbmsg_regs`, `struct pff_csr_regs`, `struct dma_mrpc_output`, and `struct switchtec_dev`. Constants define GAS offsets, event flags, MRPC payload size/status, DMA MRPC enablement, generation identifiers, active/running partition codes, NTB control bits, and event bits.

## Control Flow
The driver maps GAS regions into typed `__iomem` register pointers stored in `switchtec_dev`. MRPC operations serialize through `mrpc_mutex`, queue requests, use work and delayed work for processing and timeouts, and may use DMA output buffers. Event handling wakes waiters, increments event counters, schedules link event work, and notifies registered link callbacks. NTB-related register layouts describe partition, BAR, LUT, doorbell, and message access.

## Dependencies
The header depends on `linux/pci.h` and `linux/cdev.h`, and uses device, mutex, list, workqueue, waitqueue, atomic, DMA, and I/O memory annotations through those kernel headers.

## Integration Points
It integrates with the PCI driver, char-device userspace interface, Switchtec NTB support, MRPC command handling, firmware/flash reporting, interrupt/event handling, and DMA-capable command completion.

## Risks
Most structures mirror hardware register layout and are packed; field offsets are critical. Generation-specific fields must be interpreted according to `switchtec_gen`. MRPC state is protected by a documented mutex; accessing related fields outside it risks races. The maximum PFF CSR count bounds arrays used for link events and local PFF tracking.

## Test/Build Signals
Build signals include Switchtec PCI and NTB driver compilation. Runtime signals include successful MMIO mapping, MRPC command completion and timeout behavior, event interrupt handling, correct sys/flash info parsing per generation, and NTB doorbell/message operation.
