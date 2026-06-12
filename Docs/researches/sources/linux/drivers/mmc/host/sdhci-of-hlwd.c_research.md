# Research: sources/linux/drivers/mmc/host/sdhci-of-hlwd.c

## Purpose

This file is a compact Open Firmware SDHCI platform driver for the Nintendo Wii "Hollywood" SDHCI controller. The hardware is SDHCI-compatible enough to reuse the generic platform core, but it uses big-endian 32-bit byte-swapped register access and requires a short delay after every register write.

## Important APIs/Data Structures

- `SDHCI_HLWD_WRITE_DELAY` defines the 5 microsecond post-write delay required by the controller.
- `sdhci_hlwd_writel()`, `sdhci_hlwd_writew()`, and `sdhci_hlwd_writeb()` wrap the generic `sdhci_be32bs_*` write helpers and add the delay.
- `sdhci_hlwd_ops` supplies endian-aware read/write callbacks plus generic SDHCI clock, bus-width, reset, and signaling operations.
- `sdhci_hlwd_pdata` declares DMA quirks for 32-bit DMA address and size handling.

## Control Flow

Probe is intentionally minimal: `sdhci_hlwd_probe()` calls `sdhci_pltfm_init_and_add_host()` with `sdhci_hlwd_pdata`. The platform helper handles allocation, resource mapping, setup, and host registration. Runtime operation is then driven by the SDHCI core through `sdhci_hlwd_ops`; every write goes through the delay-wrapped helpers.

Removal and PM are delegated to `sdhci_pltfm_remove` and `sdhci_pltfm_pmops` through the platform driver structure.

## Dependencies

The driver depends on `sdhci-pltfm` and the SDHCI core big-endian byte-swapped accessors. It uses OF matching for `"nintendo,hollywood-sdhci"`, the module/platform-driver framework, and microsecond delay helpers.

## Integration Points

The OF compatible binds this driver to the Wii controller. The SDHCI platform data integrates with the generic platform host lifecycle. The only hardware-specific integration is the register accessor policy and DMA quirk set; clocking, bus width, reset, and signaling are generic SDHCI operations.

## Risks

The main risk is removing or reducing the write delay, because the source explicitly states that writes fail without it. Another risk is incorrect endianness: using normal little-endian SDHCI accessors would corrupt register fields. Because probe delegates everything to `sdhci_pltfm_init_and_add_host()`, any future hardware-specific resource needs would require expanding the probe path.

## Test/Build Signals

Build coverage requires MMC SDHCI platform support and OF. Runtime signals are simple: the `"nintendo,hollywood-sdhci"` node should probe, card detection and transfers should work, and no timeout/regression should appear under write-heavy operations such as clock changes, command submission, and resets. A focused test should confirm that DMA remains limited to the declared 32-bit constraints.
