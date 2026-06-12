# Research: sources/linux/drivers/net/ethernet/brocade/bna/bnad.h

## Purpose
`bnad.h` declares the Linux-facing adapter state, queue control structures, constants, flags, stats, and cross-file prototypes for the BNA netdev driver. It bridges Linux network/PCI APIs and the BNA core types from `bna.h`.

## Important APIs/Data Structures
- Queue defaults and limits: `BNAD_TXQ_DEPTH`, `BNAD_RXQ_DEPTH`, `BNAD_MAX_TX`, `BNAD_MAX_TXQ_PER_TX`, `BNAD_MAX_RX`, `BNAD_MAX_RXP_PER_RX`, `BNAD_MIN_Q_DEPTH`, `BNAD_MAX_RXQ_DEPTH`, `BNAD_MAX_TXQ_DEPTH`, and `BNAD_JUMBO_MTU`.
- NAPI/RX state: `struct bnad_rx_ctrl` holds `struct bna_ccb`, NAPI object, and per-CQ scheduling counters.
- Completion state: `struct bnad_completion` and `struct bnad_iocmd_comp` support synchronous waits around asynchronous BNA/BFA callbacks.
- Driver stats: `struct bnad_drv_stats` and `struct bnad_stats` hold software counters plus a pointer to BNA hardware stats.
- Per-object resources: `struct bnad_tx_res_info`, `struct bnad_rx_res_info`, `struct bnad_tx_info`, and `struct bnad_rx_info`.
- DMA unmap metadata: `struct bnad_tx_unmap`, `struct bnad_tx_vector`, `struct bnad_rx_unmap_q`, `struct bnad_rx_unmap`, and `struct bnad_rx_vector`.
- Main adapter object: `struct bnad`, containing netdev, PCI/MMIO, BNA core, queue configs, locks, timers, resources, workqueue, completions, permanent MAC, debugfs state, and flags.

## Control Flow
- This header does not implement flow, but its flags encode runtime flow between `bnad.c`, `bnad_ethtool.c`, and `bnad_debugfs.c`.
- `cfg_flags` tracks DIM, promiscuous/allmulti/default modes, and MSI-X mode. `run_flags` tracks CEE/link adjunct state, MTU set, mailbox IRQ disabled, netdev registration, DIM/stats timers, and TX priority state.
- TX/RX queue bit positions such as `BNAD_TXQ_FREE_SENT`, `BNAD_TXQ_TX_STARTED`, `BNAD_RXQ_STARTED`, and `BNAD_RXQ_POST_OK` coordinate fast-path, interrupt, cleanup, and posting decisions.

## Dependencies
- Includes Linux rtnetlink, workqueue, IPv6, etherdevice, mutex, firmware, VLAN, checksum, IP, and TCP headers.
- Includes `bna.h`, which brings in `bna_types.h` and BNA/BFI definitions used throughout the structures.
- Declares `extern const struct firmware *bfi_fw` from `cna_fwimg.c`.

## Integration Points
- `bnad.c` owns most structure initialization and all netdev/PCI/runtime behavior.
- `bnad_ethtool.c` uses queue depths, coalescing fields, stats structs, and exported setup/stat helpers.
- `bnad_debugfs.c` uses `struct bnad`, `struct bnad_drvinfo`, locking fields, and register-buffer fields.
- `cna_fwimg.c` provides `cna_get_firmware_buf`, declared here and used by probe.

## Risks
- Flexible array `struct bnad_rx_unmap_q::unmap[]` requires callers to allocate `sizeof(struct bnad_rx_unmap_q) + depth * sizeof(struct bnad_rx_unmap)` exactly; size mistakes corrupt RX buffer metadata.
- Queue-count macros reference a local variable named `bnad`, so they are context-sensitive and easy to misuse outside existing code style.
- Fast-path flags are shared across interrupt, NAPI, TX submission, and cleanup contexts; missing memory barriers in callers can turn these into races.
- `struct bnad` embeds `struct bna`, so object lifetime must ensure BNA is uninitialized before PCI/MMIO and netdev storage disappear.

## Test/Build Signals
- Header changes should trigger a full BNA driver rebuild to catch structure/prototype mismatches.
- Runtime validation should focus on queue setup, RX/TX teardown, NAPI lifecycle, debugfs register buffer lifetime, and ethtool stats/coalescing/ringparam paths that consume these declarations.
