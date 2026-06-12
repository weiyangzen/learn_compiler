# Research: sources/linux/drivers/mmc/host/mmci_qcom_dml.c

## Purpose

This file adds Qualcomm SDCC DML support to the generic MMCI driver. DML is the Data Mover Local block sitting beside the MMCI register window, used to connect SDCC transfers to BAM DMA pipes. The file installs Qualcomm-specific `mmci_host_ops` that wrap the generic DMA-engine path with DML setup and transfer-start programming.

## Important APIs/Data Structures

- DML register offsets and fields such as `DML_CONFIG`, `DML_SW_RESET`, `DML_PRODUCER_START`, `DML_CONSUMER_START`, `DML_PIPE_ID`, and producer/consumer CRCI selections define the local DML programming model.
- `qcom_variant_ops` provides `prep_data`, `unprep_data`, `get_next_data`, `dma_release`, `dma_finalize`, and `dma_error` from the generic `mmci_dmae_*` helpers, while overriding `dma_setup`, `dma_start`, and `get_datactrl_cfg`.
- `qcom_variant_init()` is the exported entry point called by the Qualcomm `variant_data` in `mmci.c`; it assigns `host->ops = &qcom_variant_ops`.
- `of_get_dml_pipe_index()` parses the `dmas` and `dma-names` DT properties to recover BAM pipe IDs for the DML pipe-ID register.

## Control Flow

- During `mmci_probe()`, the Qualcomm variant init calls `qcom_variant_init()`, installing this file's operation table.
- `qcom_dma_setup()` first initializes generic DMA channels through `mmci_dmae_setup()`. It then parses the `tx` and `rx` DMA pipe IDs, resets the DML block, disables CRCI routing, disables bypass/direct/infinite modes, writes producer and consumer logical pipe sizes, writes `DML_PIPE_ID`, and uses a memory barrier before returning.
- When a data transfer starts, `mmci_start_data()` calls `qcom_dma_start()`. It first starts the generic DMA descriptor through `mmci_dmae_start()`, then programs DML as producer for reads or consumer for writes.
- Read transfers select producer CRCI-X, disable consumer CRCI, set BAM block and transaction sizes, enable producer transfer-end, and trigger `DML_PRODUCER_START`.
- Write transfers select consumer CRCI-X, disable producer CRCI, clear producer transfer-end, and trigger `DML_CONSUMER_START`.
- `qcom_get_dctrl_cfg()` encodes the data block size as `host->data->blksz << 4` rather than using the generic power-of-two block-size encoding.

## Dependencies

- Depends on `mmci.h` for `struct mmci_host`, MMCI data-control bits, and generic DMA-engine helper declarations.
- Depends on Device Tree DMA bindings via `of_property_match_string()` and `of_parse_phandle_with_args()`.
- Depends on the MMC core for `struct mmc_data` flags and host/device access.
- Requires the generic MMCI DMA-engine code to be available because it directly calls `mmci_dmae_setup()`, `mmci_dmae_start()`, and related helpers.

## Integration Points

- Integrated only through the Qualcomm `variant_data` in `mmci.c`, which sets `.qcom_dml = true` and `.init = qcom_variant_init`.
- The DML register block is assumed to be at `host->base + DML_OFFSET`, sharing the MMCI mapping.
- The DMA names `tx` and `rx` in DT must align with the DMA channels requested by generic MMCI DMA setup and with the DML pipe IDs extracted here.
- Generic request, IRQ, and DMA completion still run in `mmci.c`; this file only handles DML initialization and DML transfer triggering.

## Risks

- `qcom_dma_start()` calls generic DMA start before programming DML, then relies on a write memory barrier after DML programming. Ordering mistakes here can race DMA with incomplete DML setup.
- Missing or malformed `dma-names`/`dmas` properties disable DMA by returning `-EINVAL` from setup after releasing generic DMA channels.
- The fixed `DML_OFFSET` assumes the DML block is laid out inside the same mapped register resource; incompatible hardware layout would require a separate mapping.
- The read/write producer-consumer split is direction-sensitive; reversing `MMC_DATA_READ` handling would route DMA through the wrong pipe.

## Test/Build Signals

- Build coverage requires `CONFIG_MMC_QCOM_DML` with the MMCI core and DMA-engine support.
- Probe-time success is visible when generic MMCI DMA channels are acquired and `qcom_dma_setup()` finds both `tx` and `rx` pipe IDs.
- Runtime signals include successful DMA reads and writes on Qualcomm SDCC hardware, with no fallback to PIO due to DML setup failure.
- DT validation should confirm `dma-names = "tx", "rx"` entries and matching `dmas` pipe arguments because those are mandatory for this helper.
