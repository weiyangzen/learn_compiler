# Research: sources/linux/sound/soc/sof/intel/hda-loader-skl.c

## Purpose
This file implements the legacy Skylake-specific code-loader DMA firmware boot path. It configures the loader stream registers directly, allocates DMA buffers and BDLs, powers/runs the DSP core, copies firmware in chunks, waits for CLDMA completion, and returns the boot core mask.

## Important APIs/Data Structures
The public entry point is `hda_dsp_cl_boot_firmware_skl()`. Important helpers include `cl_skl_cldma_setup_bdle`, stream run/clear/setup functions, SPB setup/cleanup, interrupt control, controller setup, `cl_stream_prepare_skl`, `cl_cleanup_skl`, `cl_dsp_init_skl`, `cl_skl_cldma_fill_buffer`, `cl_skl_cldma_wait_interruptible`, and `cl_copy_fw_skl`. Constants define stream control bits, BDL alignment, SPB controls, timeout, and maximum loader buffer size.

## Control Flow
Boot initializes the DSP core, retrying once if the first init fails. Initialization resets or enables the init core, prepares DMA/BDL memory, enables IPC interrupts, and waits for ROM init done. Firmware payload is stripped by `payload_offset`, copied into the CLDMA buffer in up to 32-page chunks, and each full chunk waits for CLDMA interrupt completion. The final chunk runs without interrupt and firmware status is polled for base firmware entry. Cleanup stops CLDMA and frees DMA pages.

## Dependencies
The file depends on HDA DSP core helpers, SOF firmware metadata, HDA stream register offsets, `sof_intel_hda_dev` wait queues and code-loading flag, and chip descriptors for ROM status register and init core mask.

## Integration Points
Skylake platform operation code uses this function as its firmware run callback. HDA IPC IRQ checking clears `hda->code_loading` and wakes the wait queue when CLDMA status is observed, completing the loader copy loop.

## Risks
The implementation assumes one physically contiguous DMA fragment and a firmware size bounded by DSP memory. DMA allocation failures must unwind both firmware and BDL buffers. CLDMA interrupt timeout or missing completion status aborts boot. Direct register programming makes bit definitions and ordering critical.

## Test/Build Signals
Runtime signals include ROM init done, CLDMA chunk completion logs, final firmware status reaching `FSR_STATE_ROM_BASEFW_ENTERED`, and cleanup after both success and failure. Build coverage comes from the Skylake PCI object bundle that includes this file.
