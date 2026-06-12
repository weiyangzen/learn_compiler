# Research: sources/linux/drivers/net/wireless/ath/ath10k/ahb.c

## Purpose
This file implements ath10k support for QCA4019-style AHB-connected Wi-Fi cores using a platform driver while reusing ath10k PCI/CE infrastructure for resource setup, interrupts, HIF operations, BMI exchange, and data transport.

## Important APIs/Data Structures
- `ath10k_ahb_of_match` binds compatible `qcom,ipq4019-wifi` to hardware revision `ATH10K_HW_QCA4019`.
- MMIO helpers read/write WLAN, GCC, TCSR, and SOC register spaces.
- Clock/reset helpers acquire, enable, disable, assert, and deassert the Wi-Fi clocks and reset controls.
- `ath10k_ahb_halt_axi_bus()` and `ath10k_ahb_halt_chip()` implement bus halt and core reset sequencing.
- `ath10k_ahb_interrupt_handler()` handles shared legacy IRQs and schedules NAPI through PCI helper code.
- `ath10k_ahb_hif_ops` maps the AHB transport into ath10k HIF operations, mostly via PCI helper implementations plus AHB-specific `read32`, `write32`, start/stop/power-up, and address conversion.
- `ath10k_ahb_probe()` and `ath10k_ahb_remove()` manage platform lifecycle.

## Control Flow
Platform probe obtains the hardware revision from device-tree match data, creates an ath10k core with extra PCI and AHB private storage, maps resources, configures DMA masks, initializes clocks/resets, stores AHB MMIO into the reused PCI private state, initializes PCI resources and NAPI, requests the legacy IRQ, prepares the device, reads chip ID, and registers ath10k core. Device preparation enables clocks, mirrors target CPU clock information into a scratch register, releases resets, disables interrupts, marks host ready, and waits for target initialization.

Power-up resets the chip, initializes CE pipes and PCI init config, then wakes the target CPU. HIF start enables NAPI, CE interrupts, INTx interrupts, and posts RX buffers. HIF stop disables interrupts, synchronizes IRQ, disables NAPI, and flushes PCI queues. Removal unregisters core, disables IRQs, releases resources, halts and clocks down the chip, deinitializes resources, and destroys core state.

## Dependencies
- Linux platform, OF match, clock, reset, IRQ, DMA, and MMIO APIs.
- ath10k core, debug, PCI helper, HIF, and CE infrastructure.
- QCA4019/IPQ device tree resources including memory resource 0, a `legacy` IRQ, three clocks, and five reset controls.

## Integration Points
- Built into `ath10k_pci.o` when `CONFIG_ATH10K_AHB` is enabled.
- Uses `ath10k_core_create()`, `ath10k_core_register()`, and `ath10k_core_unregister()`.
- Reuses PCI helpers for CE setup, BMI exchange, diagnostics, NAPI, IRQ masking, RX posting, and resource release.
- Supplies `ath10k_bus_ops` for CE register access and bank count.

## Risks
- AHB depends heavily on PCI helper internals; PCI private layout or semantics changes can affect AHB.
- Reset and AXI halt sequencing is hardware-sensitive, with only short polling timeouts.
- Resource error paths must keep clock/reset/MMIO/IRQ state balanced.
- `ath10k_ahb_hif_start()` contains a duplicated debug log line in this source snapshot.
- Unsupported hardware revisions fall back to assumptions such as one memory bank.

## Test/Build Signals
- Build with `CONFIG_ATH10K_AHB`, `CONFIG_ATH10K_PCI`, OF, and reset-controller support.
- Runtime signals include platform probe, successful clock/reset acquisition, target init wait completion, valid chip ID, CE initialization, NAPI/IRQ activity, firmware boot, and clean remove with the chip halted and clocks disabled.
