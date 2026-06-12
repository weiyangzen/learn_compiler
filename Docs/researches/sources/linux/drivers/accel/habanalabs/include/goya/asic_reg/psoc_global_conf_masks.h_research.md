# Research: sources/linux/drivers/accel/habanalabs/include/goya/asic_reg/psoc_global_conf_masks.h

## Purpose
This header supplies the bitfield definitions for the pSOC global-configuration block. It describes how software encodes boot sequencing, reset and strap state, scratchpads and semaphores, interrupt summaries, pad configuration, and miscellaneous platform status inside the global configuration registers.

## Important APIs/Data Structures
The API is the `PSOC_GLOBAL_CONF_*_SHIFT` and `*_MASK` macro set. Important structures include boot-state and boot-source fields, one-bit enables like `PCI_FW_FSM`, `SPI_MEM_EN`, `PRSTN`, and `PCIE_EN`, dense status words such as `SPI_IMG_STS`, `BTL_STS`, timeout/peripheral interrupt summaries, identification fields in `TARGETID`, manual and unit reset masks, watchdog and reset-source bits, and pad-bank configuration fields for 1.8V/3.3V and default pad selection.

## Control Flow
The file implies several firmware-style state machines. Boot code would inspect strap, SPL-source, image-status, and boot FSM fields, possibly write software override controls for boot or BTM FSMs, then move through reset-release and peripheral-enable stages. Runtime service code would use scratchpads/semaphores for coordination and read interrupt summary, app-status, and failure-code fields for diagnosis.

## Dependencies
Address-level use depends on `psoc_global_conf_regs.h`. Semantic use depends on the wider pSOC firmware and reset architecture, because many fields represent global state transitions rather than local register toggles. Generic MMIO helpers and any bootloader/firmware contracts are implicit dependencies too.

## Integration Points
This mask set sits at the center of platform orchestration. It integrates with PCIe enablement, SPI boot selection, I2C debug/slave control, eMMC and MII status, reset distribution across compute and SRAM blocks, watchdog handling, and pad/power-bank configuration chosen during board bring-up.

## Risks
This is a high-impact register family: bad writes can change reset topology, boot source, or pad electrical configuration. Several fields are wide status or summary words that look writable by shape alone, so code must distinguish control from observation. Manual reset and unit-reset masks are especially dangerous because a wrong bit can isolate major functional units.

## Test/Build Signals
Build-time evidence is limited to correct macro use. Runtime signals would include boot FSM fields progressing as expected, semaphores and scratchpads preserving values, reset-source and failure-code fields matching induced scenarios, and interrupt summary bits toggling when corresponding peripherals or timeout sources are exercised.
