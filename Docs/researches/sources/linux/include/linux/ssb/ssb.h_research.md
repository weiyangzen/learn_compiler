# Research: sources/linux/include/linux/ssb/ssb.h

## Purpose
This is the main Sonics Silicon Backplane API header. It defines SSB bus, device, driver, SPROM, board, host-bus registration, MMIO access, DMA translation, power management, and core enable/disable interfaces.

## Important APIs/Data Structures
Important structures include `ssb_sprom`, `ssb_sprom_core_pwr_info`, `ssb_boardinfo`, `ssb_bus_ops`, `ssb_device`, `ssb_driver`, `ssb_bus`, and `ssb_init_invariants`. APIs include `ssb_driver_register()`, `ssb_driver_unregister()`, host registration functions for SoC/PCI/PCMCIA/SDIO, `ssb_bus_unregister()`, SPROM helpers, bus suspend/resume/powerup/powerdown, `ssb_device_is_enabled()`, `ssb_device_enable()`, `ssb_device_disable()`, `ssb_read*()`, `ssb_write*()`, `ssb_dma_translation()`, and address-match helpers.

## Control Flow
Host code registers an SSB bus for the relevant transport. The bus discovers cores, stores each core as an `ssb_device`, and binds matching `ssb_driver` instances through the driver model. MMIO helpers dispatch through `ssb_bus_ops`, allowing PCI, PCMCIA, SDIO, or SoC access paths. Power and enable helpers operate at bus and core granularity.

## Dependencies
It depends on the Linux device model, PCI, DMA mapping, platform devices, GPIO, spinlocks, lists, module device IDs, and the SSB register and core-driver headers included near the middle of the file.

## Integration Points
The header ties Broadcom backplane core drivers to host buses, board/SPROM data, embedded platform glue, PCI host wrappers, GPIO/watchdog support, and chipcommon/MIPS/extif/PCI core helper headers.

## Risks
Risks include using host-bus union members without checking `bustype`, touching internal-only fields, MMIO window races without `bar_lock`, stale SPROM data, and config-dependent missing APIs for optional host or embedded support.

## Test/Build Signals
Signals include builds with SSB PCI, PCMCIA, SDIO, SPROM, embedded, GPIO, and block-I/O options. Runtime signals include device discovery, driver probe/remove, MMIO read/write correctness, suspend/resume, powerdown/powerup sequencing, and SPROM fallback behavior.
