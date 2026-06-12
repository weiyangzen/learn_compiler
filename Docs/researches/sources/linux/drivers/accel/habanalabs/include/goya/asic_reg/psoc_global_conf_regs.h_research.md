# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/psoc_global_conf_regs.h

## Purpose
This header assigns MMIO offsets for the pSOC global-configuration block, which appears to be one of the central platform-control surfaces on Goya. It exposes boot-sequencer state, large scratchpad and semaphore banks, application status, interrupt summaries, reset controls, straps, and pad configuration.

## Important APIs/Data Structures
The `mmPSOC_GLOBAL_CONF_*` register namespace includes four `NON_RST_FLOPS` words, the early boot and PCI firmware FSM controls, thirty-two `SCRATCHPAD_*` and thirty-two `SEMAPHORE_*` words, warm reboot and boot-source registers, I2C debug and slave controls, application and bootloader status, timeout/peripheral/AXI interrupt summaries, `TARGETID`, media and MII configuration, strap and memory-repair registers, outstanding transaction tracking, manual reset control, unit reset release, PRSTN/watchdog masks, reset source, and pad-voltage/selection registers.

## Control Flow
The register layout implies a platform-management flow rather than a single linear algorithm. Early boot code interacts with FSM and timeout registers, then board-management or firmware code exchanges state through scratchpads and semaphores, then runtime service code uses status and interrupt summary registers to monitor the platform. Reset and pad registers form a separate privileged path for power-on bring-up, recovery, or lab diagnostics.

## Dependencies
Bitfield interpretation depends on `psoc_global_conf_masks.h`. Functional use depends on nearly every major subsystem mentioned by the register names: PCIe, SPI, I2C, eMMC, MII, SRAM, DMA, TPC, MME, CPU, and global reset/watchdog logic.

## Integration Points
This block is an integration hub for firmware and low-level driver code. Scratchpads and semaphores are natural boundaries between boot ROM, bootloader, firmware, and host driver stages. Reset and pad-control registers tie it into board initialization, while peripheral interrupt summaries and target identity registers tie it into operational monitoring and platform discovery.

## Risks
The block mixes benign state-sharing registers with dangerous platform controls in one namespace. Bulk initialization code that writes broad ranges would be hazardous. The many indexed scratchpad and semaphore registers also invite accidental overlap between software components if ownership is not clearly defined.

## Test/Build Signals
The build signal is successful inclusion of the generated macros. Runtime validation should include scratchpad persistence, semaphore coordination, correct target ID readout, expected boot and app status changes across boot phases, reset-source visibility after induced resets, and correct response from pad and reset control paths in board-level tests.
