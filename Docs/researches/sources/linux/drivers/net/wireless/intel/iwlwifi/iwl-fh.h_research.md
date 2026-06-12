# Research: sources/linux/drivers/net/wireless/intel/iwlwifi/iwl-fh.h

## Purpose
`iwl-fh.h` defines the Flow Handler (FH/RFH/TFH) register layout and DMA descriptor formats used by the iwlwifi PCIe transport. It is a hardware contract header: callers use these constants and structures to program receive buffer rings, transmit frame descriptor rings, byte count tables, keep-warm memory, internal service DMA, and IMR copy paths.

## Important APIs/Data Structures
- `FH_MEM_CBBC_QUEUE()` maps a TX queue id to the correct TFD circular-buffer base register, with separate paths for gen2 TFH hardware, legacy queues 0-15, 16-19, and 20-31.
- RX ring constants include `FH_RSCSR_CHNL0_*`, `FH_MEM_RCSR_CHNL0_CONFIG_REG`, RFH multi-queue tables, and queue sizing macros such as `RX_QUEUE_SIZE`, `RX_POOL_SIZE()`, and `RX_QUEUE_CB_SIZE()`.
- TX data structures include `struct iwl_tfd_tb`, `struct iwl_tfd`, `struct iwl_tfh_tb`, `struct iwl_tfh_tfd`, and `struct iwl_bc_tbl_entry`.
- DMA helper `iwl_get_dma_hi_addr()` extracts high 36-bit DMA address bits for legacy descriptors.

## Control Flow
This header has no runtime control flow beyond small inline address helpers. Runtime code includes it when configuring RX/TX DMA rings, dumping FH/RFH state, programming service DMA, or filling TFD entries.

## Dependencies
It depends on Linux bitfield/types helpers and `iwl-trans.h` for `struct iwl_trans`, hardware generation flags, and queue limits. Its values are consumed by PCIe transport internals, `iwl-io.c`, scheduler helpers, and debug dump paths.

## Integration Points
The register constants are the shared vocabulary between transport setup/teardown, interrupt RX processing, TX reclaim, firmware loading, IMR debug copying, and error dumps. Gen2-specific registers (`TFH_*`, `RFH_*`) coexist with legacy FH addresses, so callers must branch on `trans->mac_cfg->gen2` or multi-queue capability.

## Risks
Register offsets and bit masks are hardware ABI. A wrong constant can corrupt DMA programming or make reset/debug collection misleading. Queue helpers warn on unsupported queue ids but still compute addresses for some out-of-range cases; callers must validate queue ranges before programming hardware. Descriptor packing and DMA alignment assumptions are sensitive to compiler layout and hardware generation.

## Test/Build Signals
Build coverage comes from all iwlwifi PCIe transport objects that include this header. Useful runtime signals are successful firmware boot, RX/TX traffic, absence of DMA faults, correct FH/RFH debugfs dumps, and no `WARN_ON_ONCE()` from queue address helpers.
