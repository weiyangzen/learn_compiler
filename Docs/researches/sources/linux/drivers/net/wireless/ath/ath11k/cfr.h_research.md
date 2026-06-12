# Research: sources/linux/drivers/net/wireless/ath/ath11k/cfr.h

## Purpose
`cfr.h` defines the public interface and data formats for ath11k Channel Frequency Response support. It includes host metadata structures emitted to userspace, DMA header definitions, LUT/counter state, per-peer capture parameters, and feature-gated function prototypes/stubs.

## Important APIs and data structures
- Capture constants define ring sizing, event timeout, maximum enabled CFR clients, LUT cap, magic values, vendor id, platform type, tone counts, and DMA header bitfields.
- `struct ath11k_cfr_peer_tx_param` holds WMI TX capture event metadata used for correlation and header generation.
- `struct cfr_metadata` and `struct ath11k_csi_cfr_header` define the packed userspace record header.
- `struct ath11k_cfr_dma_hdr` describes the firmware DMA payload prefix.
- `struct ath11k_look_up_table` stores pending DBR/TX correlation state, payload pointers, PPDU IDs, timestamps, header, and held buffer.
- `struct ath11k_cfr` owns the DBR ring, locks, LUT, debugfs/relay handles, counters, phymode, and unassociated peer pool.
- Public APIs initialize/deinitialize CFR, update LUT addresses, configure peers, handle WMI capture events, and expose CFR DBR state.

## Control flow
When `CONFIG_ATH11K_CFR` is enabled, the prototypes in this header bind `core.c`, `dbring.c`, WMI event handling, and peer-management code to the implementation in `cfr.c`. When disabled, inline stubs preserve buildability and make CFR operations no-ops or return neutral values.

## Dependencies
The header includes `dbring.h` and `wmi.h`, and references `struct ath11k`, `struct ath11k_base`, `struct ath11k_sta`, `enum wmi_phy_mode`, WMI chain constants, and direct-buffer modules. It is included by `core.h`, making `struct ath11k_cfr` available inside `struct ath11k` only under the CFR config guard.

## Integration points
`struct ath11k_per_peer_cfr_capture` in `core.h` uses capture method and bandwidth enums from this header. `dbring.c` references CFR APIs to update LUT physical addresses and dispatch buffer release events. `core.c` invokes `ath11k_cfr_init()` and `ath11k_cfr_deinit()` as part of pdev lifecycle. Debugfs/relay output format consumers depend on the packed metadata layout and magic values.

## Risks
The packed metadata/header structures are userspace-facing; changes can break capture decoders. Compile-time stubs can hide missing CFR functionality if callers do not check hardware and service support. The maximum enabled clients and LUT size are fixed constants that must remain compatible with firmware direct-buffer capabilities. DMA header bitfield definitions must match firmware output exactly.

## Test/build signals
Build both with and without `CONFIG_ATH11K_CFR` to exercise real prototypes and stubs. Runtime validation includes CFR init succeeding only when firmware advertises support, capture files appearing in debugfs, relay output with start/end magic, and clean deinit without held buffer leaks.
