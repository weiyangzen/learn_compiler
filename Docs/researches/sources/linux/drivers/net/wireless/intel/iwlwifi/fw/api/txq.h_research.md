# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/fw/api/txq.h

## Purpose

`txq.h` defines firmware-facing transmit queue and FIFO identifiers plus the dynamic TX queue allocation command ABI. It describes queue number ranges, FIFO mappings for different hardware generations, default queue sizes, and command/response payloads used to enable queues.

## Important APIs and Data Structures

- `iwl_mvm_dqa_txq` assigns special and pooled dynamic queue numbers for command, auxiliary, P2P device, monitor injection, groupcast, BSS client, management, AP probe response, and data queues.
- `iwl_mvm_tx_fifo`, `iwl_gen2_tx_fifo`, and `iwl_bz_tx_fifo` enumerate firmware TX FIFOs for legacy, gen2, and Bz-era devices, including command, management, beacon, VO/VI/BE/BK, multicast, and general-purpose FIFOs.
- `iwl_tx_queue_cfg_actions` contains queue enable and short-TFD-format flags.
- Queue-size constants include `IWL_DEFAULT_QUEUE_SIZE_EHT`, `IWL_DEFAULT_QUEUE_SIZE_HE`, `IWL_DEFAULT_QUEUE_SIZE`, `IWL_MGMT_QUEUE_SIZE`, and `IWL_CMD_QUEUE_SIZE`.
- `iwl_tx_queue_cfg_cmd` carries station ID, TID, flags, circular-buffer size exponent, byte-count table DMA address, and TFD ring DMA address.
- `iwl_tx_queue_cfg_rsp` returns assigned queue number, failure flags, initial write pointer, and reserved padding.

## Control Flow

The host allocates DMA resources for a byte-count table and TFD circular buffer, chooses station ID and TID ownership, encodes the buffer size, and sends `iwl_tx_queue_cfg_cmd` with enable/format flags. Firmware binds the queue to a station/TID and returns the queue number and starting write pointer in `iwl_tx_queue_cfg_rsp`. TX commands can then be submitted through the configured queue.

## Dependencies

The header depends on kernel endian types and queue/FIFO constants consumed by the transport and TX path. It is conceptually tied to `tx.h` scheduler/flush commands and `sta.h` station IDs, although it does not include those headers directly.

## Integration Points

TX queue configuration integrates with transport DMA setup, scheduler queue allocation, station/TID lifecycle, aggregation setup, management and command queues, beacon/groupcast routing, monitor injection, and generation-specific FIFO selection. The response queue number becomes an input to TX submission and later flush/BA accounting.

## Risks

DMA address fields and buffer-size encoding must match the allocated rings exactly. A wrong station/TID binding can route traffic to the wrong peer or break aggregation. Queue-number ranges overlap by purpose, so consumers must respect reserved queues and hardware-generation FIFO differences. Short vs. regular TFD format must match transport ring format.

## Test and Build Signals

Build signals include successful compilation of queue allocation and TX path consumers using the enum names and queue-size constants. Runtime validation should cover command, management, data, AP/GO groupcast, auxiliary/P2P, and aggregated queues; queue allocation failure handling; correct write-pointer initialization; and TX/flush behavior after queue configuration.
