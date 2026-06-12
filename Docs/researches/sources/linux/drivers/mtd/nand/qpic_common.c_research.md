# Research: sources/linux/drivers/mtd/nand/qpic_common.c

## Purpose

`qpic_common.c` provides shared DMA and allocation helpers for Qualcomm QPIC NAND controller drivers. It abstracts BAM and ADM descriptor preparation, descriptor submission, register/data DMA read/write helpers, BAM transaction allocation, register-read buffer synchronization, and controller resource cleanup.

## Important APIs/Data Structures

Exported APIs include `qcom_alloc_bam_transaction()`, `qcom_free_bam_transaction()`, `qcom_clear_bam_transaction()`, `qcom_qpic_bam_dma_done()`, `qcom_nandc_dev_to_mem()`, `qcom_prepare_bam_async_desc()`, `qcom_prep_bam_dma_desc_cmd()`, `qcom_prep_bam_dma_desc_data()`, `qcom_prep_adm_dma_desc()`, `qcom_read_reg_dma()`, `qcom_write_reg_dma()`, `qcom_read_data_dma()`, `qcom_write_data_dma()`, `qcom_submit_descs()`, `qcom_clear_read_regs()`, `qcom_nandc_alloc()`, and `qcom_nandc_unalloc()`. The main shared structures are `struct qcom_nand_controller`, `struct bam_transaction`, `struct desc_info`, BAM command elements, scatterlists, DMA descriptors, and controller property flags such as `supports_bam`.

## Control Flow

Allocation sets a 32-bit DMA mask, allocates the controller data buffer, register shadow structures, register-read buffer, and either BAM channels (`tx`, `rx`, `cmd`) plus an initial BAM transaction or one ADM `rxtx` channel. Operation helpers append register or data transfers to BAM scatterlists or create ADM descriptors immediately. `qcom_submit_descs()` completes any pending BAM scatterlist ranges, submits all descriptors in `desc_list`, issues pending channels, waits for BAM completion or ADM sync completion, then unmaps all scatterlists and frees descriptor wrappers. `qcom_clear_read_regs()` resets the read cursor and syncs the mapped register-read buffer back to the device for BAM.

## Dependencies

The file depends on Linux DMAengine, DMA mapping, Qualcomm ADM and BAM DMA extensions, clocks/platform headers indirectly through the shared controller type, completions, scatterlists, lists, allocation helpers, and `<linux/mtd/nand-qpic-common.h>` for QPIC controller structures, register constants, and helper macros.

## Integration Points

Qualcomm NAND controller implementations call these helpers while building NAND command sequences. Register helpers translate special command-valid and device-command offsets through `dev_cmd_reg_addr()`. BAM paths use per-controller `cmd_chan`, `tx_chan`, and `rx_chan`; ADM paths use `chan` plus optional CRCI flow control fields. The file exports symbols for use by related QPIC raw NAND or SPI NAND controller modules.

## Risks

BAM transaction arrays are pre-sized from `max_cwperpage`; underestimating codewords or command/data elements causes array-full failures. `qcom_submit_descs()` assumes a valid last command descriptor for BAM callback installation. DMA mappings must be unmapped on every error path, and descriptor list cleanup is central to avoiding leaks. Register read buffer synchronization is required for BAM coherency. Timeout returns can leave hardware state for the caller to recover.

## Test/Build Signals

Build signals include successful compilation with Qualcomm BAM/ADM DMA headers and exported symbols consumed by QPIC controller drivers. Runtime signals include successful DMA channel requests, no "array is full" diagnostics under maximum page/codeword workloads, descriptor completion before `QPIC_NAND_COMPLETION_TIMEOUT`, correct ONFI parameter/ID/status register reads, data transfer correctness, and clean channel release/unmap in remove or probe-failure paths.
