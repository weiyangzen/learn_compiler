# Research: sources/linux/drivers/net/wireless/ath/ath12k/dbring.h

## Purpose

`dbring.h` defines the ath12k direct-buffer ring interface used by modules that receive firmware DMA payloads outside the normal packet RX path. It supplies buffer element formats, release-event wrappers, capability records, ring state, and setup/cleanup/function prototypes.

## Important APIs and Data Structures

`struct ath12k_dbring_element` stores the DMA address and flexible payload. `struct ath12k_dbring_data` passes payload pointer, size, and WMI metadata to module handlers. `struct ath12k_dbring_buf_release_event` wraps parsed WMI fixed fields, buffer entries, metadata entries, and counts. `struct ath12k_dbring_cap` records firmware-advertised pdev/module capability and minimum buffer requirements.

`struct ath12k_dbring` owns a refill `dp_srng`, IDR buffer table, IDR lock, HP/TP DMA addresses, buffer sizing/alignment, pdev id, WMI response batching, timeout, and module handler callback. Prototypes cover configuration, WMI setup, buffer setup, SRNG setup, release-event handling, capability lookup, and cleanup.

## Control Flow

The intended sequence is capability lookup with `ath12k_dbring_get_cap()`, SRNG setup, callback policy setup, buffer setup/fill, WMI firmware configuration, release-event handling, and finally SRNG and buffer cleanup. Release events route completed DMA buffers to the ring handler and replenish them.

## Dependencies

The header includes Linux types, IDR, spinlock, and `dp.h`. It uses WMI direct-buffer enums and DMA release metadata types through included dependencies. It also references `struct ath12k`, `struct ath12k_base`, and `struct ath12k_wmi_*` types.

## Integration Points

Module-specific users such as spectral support are expected to embed or own `struct ath12k_dbring` instances and register handlers. WMI capability and release parsing code uses the capability and event structures. DP/HAL provides the SRNG backing.

## Risks

The callback runs in the release path and must respect locking and allocation context chosen by implementation. Buffer alignment and minimum size are firmware-provided; wrong capability values can cause DMA overwrite or invalid payload interpretation. The IDR maximum limits active buffers and must match ring capacity. Cleanup must destroy both DMA mappings and IDR entries.

## Test and Build Signals

Build signals require DP and WMI type compatibility. Runtime validation should exercise capability discovery, buffer fill count, WMI ring configuration, release-event parsing, handler invocation, and cleanup without leaked IDR entries or DMA mappings.
