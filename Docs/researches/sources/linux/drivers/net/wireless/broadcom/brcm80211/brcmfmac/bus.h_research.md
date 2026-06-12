# Research: sources/linux/drivers/net/wireless/broadcom/brcm80211/brcmfmac/bus.h

## Purpose

`bus.h` defines the shared contract between the brcmfmac common driver and its concrete bus transports. It abstracts SDIO, USB, and PCIe details behind `struct brcmf_bus`, its operation table, state flags, protocol selection, firmware vendor metadata, and small inline wrappers used by higher layers. The file also exposes common-layer entry points that bus drivers call when a dongle appears, disappears, sends frames, crashes, or needs reset/coredump handling.

## Important APIs and Data Structures

- `enum brcmf_fwvendor` identifies firmware vendor families (`WCC`, `CYW`, `BCA`) plus sentinel values; higher code uses this for firmware-specific behavior.
- `enum brcmf_bus_state` exposes whether the bus can transfer frames: `BRCMF_BUS_DOWN` or `BRCMF_BUS_UP`.
- `enum brcmf_bus_protocol_type` selects the host/dongle protocol: `BRCMF_PROTO_BCDC` or `BRCMF_PROTO_MSGBUF`.
- `enum brcmf_blob_type` names firmware blob classes retrievable through the bus, currently CLM and TX capability blobs.
- `struct brcmf_bus_ops` is the central transport vtable. Mandatory paths include stop, data tx, control tx/rx, and remove semantics; optional paths include preinit, tx queue access, WoWL configuration, RAM sizing, memory dump, firmware blob retrieval, debugfs setup, and bus reset.
- `struct brcmf_bus_msgbuf` describes msgbuf common rings, flow rings, receive offset, buffer post limits, and submission/completion ring capacities.
- `struct brcmf_bus_stats` tracks packet copy-on-write and copy-on-write failure counts with atomics.
- `struct brcmf_bus` binds a concrete transport private pointer (`sdio`, `usb`, or `pcie`) to the common driver (`drvr`), device, state, ops, protocol metadata, firmware vendor, feature booleans, msgbuf parameters, and list linkage.
- Inline wrappers such as `brcmf_bus_txdata()`, `brcmf_bus_txctl()`, `brcmf_bus_rxctl()`, `brcmf_bus_wowl_config()`, `brcmf_bus_get_memdump()`, and `brcmf_bus_remove()` provide null-handled optional callbacks and uniform call signatures.
- Common-layer functions declared for bus users include `brcmf_alloc()`, `brcmf_attach()`, `brcmf_detach()`, `brcmf_free()`, `brcmf_rx_frame()`, `brcmf_rx_event()`, `brcmf_dev_reset()`, `brcmf_dev_coredump()`, `brcmf_fw_crashed()`, and `brcmf_bus_change_state()`.
- Conditional registration helpers expose no-op fallbacks for disabled bus types: `brcmf_sdio_register/exit`, `brcmf_usb_register/exit`, and `brcmf_pcie_register/exit`.

## Control Flow

Transport drivers populate `struct brcmf_bus` and `struct brcmf_bus_ops`, then notify the common layer with allocation/attach routines. Runtime traffic flows through inline wrappers: data frames go through `txdata`, control commands through `txctl`/`rxctl`, and shutdown through `stop`/`remove`. Optional facilities use defensive wrappers: missing `preinit` succeeds, missing tx queue returns `ERR_PTR(-ENOENT)`, missing memory dump or reset returns `-EOPNOTSUPP`, missing RAM size returns zero, and missing `remove` falls back to `device_release_driver()`.

Inbound traffic reverses the relationship: bus code calls `brcmf_rx_frame()` for data and `brcmf_rx_event()` for asynchronous firmware events. Bus-level exceptional states are surfaced through `brcmf_dev_reset()`, `brcmf_dev_coredump()`, and `brcmf_fw_crashed()`, while `brcmf_bus_change_state()` updates the globally visible bus state used by upper layers.

## Dependencies

This header depends on Linux kernel device, firmware, kernel, sk_buff, list, and atomic infrastructure through included or transitively included headers. It also depends on brcmfmac-local declarations from `debug.h` and forward declarations of transport-private device types (`brcmf_sdio_dev`, `brcmf_usbdev`, `brcmf_pciedev`), common driver state (`brcmf_pub`), msgbuf ring state (`brcmf_commonring`), packet queues (`pktq`), and module parameters (`brcmf_mp_device`).

The compile-time bus registration API is controlled by `CONFIG_BRCMFMAC_SDIO`, `CONFIG_BRCMFMAC_USB`, and `CONFIG_BRCMFMAC_PCIE`.

## Integration Points

- `cfg80211.c` and other upper-layer files inspect `drvr->bus_if->state`, `chip`, `fwvid`, and WoWL callbacks through this interface.
- Bus implementations must honor callback semantics documented in `struct brcmf_bus_ops`, especially that `txdata` is called with interrupts disabled and must eventually trigger common tx completion.
- Firmware download, debug, crash dump, reset, and WoWL paths depend on optional callbacks; upper layers must tolerate unsupported operations.
- Msgbuf users consume `struct brcmf_bus_msgbuf` ring and capacity information when the bus protocol is `BRCMF_PROTO_MSGBUF`.
- The common layer exposes attachment and teardown hooks for transport probes/removals, making this header the primary boundary between physical transport modules and shared brcmfmac behavior.

## Risks

- Several inline wrappers assume mandatory callbacks are present. If a bus registers an incomplete `ops` table for mandatory functions, null dereferences are possible.
- `brcmf_bus_get_blob()` does not check whether `ops->get_blob` is null, unlike several optional wrappers. That makes callback population requirements important even though blob availability is conceptually optional.
- State is shared across bus and upper layers, so incorrect `BRCMF_BUS_UP/DOWN` transitions can cause cfg80211 paths to issue firmware commands during invalid transport states.
- The union in `struct brcmf_bus` requires consumers to respect `proto_type` and bus registration context; using the wrong private pointer member would be type-unsafe.
- Optional callback fallbacks differ by function, so callers must understand whether unsupported means success, zero, `ERR_PTR`, or `-EOPNOTSUPP`.

## Test and Build Signals

- This header has no standalone tests; build validation comes from compiling enabled brcmfmac transport combinations.
- Important build configurations include SDIO-only, USB-only, PCIe-only, and combinations of `CONFIG_BRCMFMAC_SDIO`, `CONFIG_BRCMFMAC_USB`, and `CONFIG_BRCMFMAC_PCIE`.
- Compile failures around this file usually indicate mismatched bus callback signatures, missing forward declarations, or configuration-gated registration paths.
- Runtime signals include successful `brcmf_attach()` after bus probe, transitions to `BRCMF_BUS_UP`, working control tx/rx, clean `brcmf_detach()`, and sane behavior when optional callbacks such as reset, memdump, or WoWL are absent.
