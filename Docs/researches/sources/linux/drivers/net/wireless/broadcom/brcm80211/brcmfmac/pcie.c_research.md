# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/pcie.c

## Purpose
`pcie.c` implements the Broadcom/Cypress `brcmfmac` PCIe bus backend. It owns PCI device probing, BAR mapping, chip-core access, firmware/NVRAM/blob selection and download, shared RAM discovery, MSGBUF DMA ring setup, interrupt/mailbox handling, firmware console/debug hooks, WoWLAN/D3 power transitions, reset, coredump memory access, and PCI driver registration.

## Important APIs/Data Structures
- `struct brcmf_pciedev_info` is the central per-device state: PCI device, mapped register/TCM windows, chip info, firmware names/blobs, mailbox wait state, DMA index buffers, shared-ring metadata, module settings, OTP parameters, and debug console timer state.
- `struct brcmf_pcie_shared_info` mirrors firmware shared RAM layout: TCM base, protocol flags/version, common/flow rings, rx offset, mailbox addresses, console addresses, scratch/ring-update DMA buffers, and advertised ring limits.
- `struct brcmf_pcie_ringbuf` wraps `struct brcmf_commonring` with DMA handle, host/firmware index locations, ring id, and device pointer.
- `brcmf_pcie_bus_ops` exposes this transport to the common driver through `.preinit`, `.txdata`, `.txctl`, `.rxctl`, `.wowl_config`, `.get_ramsize`, `.get_memdump`, `.get_blob`, `.debugfs_create`, `.reset`, and `.remove`.
- `brcmf_pciedrvr` is the Linux `pci_driver`; `brcmf_pcie_register()` and `brcmf_pcie_exit()` register/unregister it.
- `brcmf_pcie_fwnames[]`, `drvdata[]`, and `brcmf_pcie_devid_table[]` connect chip/revision/device IDs to firmware name families and firmware vendor behavior.

## Control Flow
Probe starts in `brcmf_pcie_probe()`: it allocates device/bus/msgbuf objects, attaches chip-core discovery through `brcmf_chip_attach()` using `brcmf_pcie_buscore_ops`, selects register offsets based on PCIE2 core revision, obtains module parameters, initializes `brcmf_bus`, calls `brcmf_alloc()`, optionally parses OTP for WCC/BCA boards, prepares a firmware request, and launches asynchronous firmware loading.

Firmware completion enters `brcmf_pcie_setup()`. It attaches PCIe-specific config, obtains RAM info, adjusts RAM size if the firmware embeds a `SMAR` size footer, downloads code/NVRAM through `brcmf_pcie_download_fw_nvram()`, waits for firmware to publish shared RAM, initializes common rings and scratch buffers, requests IRQs, links common/flow rings into `bus->msgbuf`, calls `brcmf_attach()`, and starts debug console polling when enabled.

Runtime interrupts are split between `brcmf_pcie_quick_check_isr()` and `brcmf_pcie_isr_thread()`. The quick handler checks mailbox status and wakes the threaded handler. The thread disables interrupts, clears mailbox bits, handles D2H mailbox data such as deep-sleep requests, D3 acknowledgements, and firmware halt notifications, dispatches MSGBUF completions via `brcmf_proto_msgbuf_rx_trigger()`, then re-enables interrupts.

Ring operation is callback-driven from `commonring`: write/read pointer callbacks update either firmware TCM indices or coherent DMA index memory, and `brcmf_pcie_ring_mb_ring_bell()` notifies firmware through H2D mailbox 0. Suspend uses `brcmf_pcie_pm_enter_D3()` to tell firmware about D3 and wait for a mailbox ACK; resume either performs a hot D0 inform path or tears down and reprobes.

## Dependencies
This file depends on Linux PCI, firmware, DMA, IRQ, debugfs, timer, random, and I/O APIs. Internal dependencies include `bus.h`, `commonring.h`, `msgbuf.h`, `firmware.h`, `chip.h`, `core.h`, `common.h`, and `pcie.h`. It also relies on Broadcom chip/core constants from `soc.h`, `chipcommon.h`, `brcmu_utils.h`, `brcmu_wifi.h`, and `brcm_hw_ids.h`.

## Integration Points
- Registers as the PCI transport selected by PCI IDs and exports a `brcmf_bus` configured for `BRCMF_PROTO_MSGBUF`.
- Feeds common MSGBUF rings into `bus->msgbuf`, where protocol code owns packet/control flow above the bus.
- Calls `brcmf_attach()`/`brcmf_detach()` and `brcmf_alloc()`/`brcmf_free()` to join and leave the common brcmfmac core.
- Provides firmware blobs to higher layers through `.get_blob` and memory dumps through `.get_memdump`.
- Reports firmware crashes through `brcmf_fw_crashed()` and optional coredump integration through `brcmf_dev_coredump`.

## Risks
- Shared RAM offsets, protocol versions, DMA index format, and ring sizes must exactly match firmware; mismatch causes setup failure or corrupt ring traffic.
- Error cleanup spans asynchronous firmware callbacks, IRQs, DMA buffers, mapped BARs, bus objects, firmware blobs, and chip state; missing one step can leak resources or leave the PCI function active.
- Mailbox handshakes for D3/deep sleep are timing-sensitive and include hardware workarounds for older cores.
- OTP parsing and Apple board-type synthesis are bounded but affect firmware selection; malformed OTP can prevent board-specific firmware lookup.
- The reset/resume fallback reprobes the same PCI device after detaching chip state, so state ordering is fragile.

## Test/Build Signals
- Build coverage requires `CONFIG_BRCMFMAC_PCIE` and related brcmfmac MSGBUF support; compile-time signals include valid PCI ID tables, firmware mapping macros, and PM/debug conditional paths.
- Runtime success is visible through firmware request completion, "Shared RAM addr" and PCIe protocol version logs, successful ringbuffer initialization, IRQ registration, and `brcmf_attach()` success.
- Failure paths emit "Dongle setup failed", invalid shared RAM/protocol messages, D3 timeout messages, firmware halt notifications, or PCI resource mapping errors.
