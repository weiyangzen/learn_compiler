# Research: sources/linux/drivers/ata/sata_fsl.c

## Purpose
This file implements a Freescale platform SATA host driver with one-port-per-controller design, NCQ/PMP support, custom command header and descriptor rings, sysfs tuning knobs, and controller-specific reset/error handling.

## Important APIs/data structures
- Descriptor/state structures: `struct cmdhdr_tbl_entry`, `struct command_desc`, `struct prde`, `struct sata_fsl_port_priv`, and `struct sata_fsl_host_priv`.
- Sysfs control helpers: `fsl_sata_set_irq_coalescing()`, `fsl_sata_intr_coalescing_show/store()`, and `fsl_sata_rx_watermark_show/store()`.
- Command preparation and issue: `sata_fsl_qc_prep()`, `sata_fsl_fill_sg()`, `sata_fsl_setup_cmd_hdr_entry()`, `sata_fsl_qc_issue()`, `sata_fsl_qc_fill_rtf()`.
- SCR accessors `sata_fsl_scr_read()` / `sata_fsl_scr_write()`.
- Port interrupt lifecycle: `sata_fsl_freeze()`, `sata_fsl_thaw()`, `sata_fsl_error_intr()`, `sata_fsl_host_intr()`, `sata_fsl_interrupt()`.
- Port lifecycle: `sata_fsl_port_start()` / `sata_fsl_port_stop()`.
- Reset and classification: `sata_fsl_dev_classify()`, `sata_fsl_hardreset()`, `sata_fsl_softreset()`, `sata_fsl_error_handler()`.
- Controller setup: `sata_fsl_init_controller()`, `sata_fsl_probe()`, suspend/resume hooks.

## Control flow
`sata_fsl_probe()` maps the controller registers from OF resources, allocates `sata_fsl_host_priv`, chooses data-snoop flags based on compatible string, allocates an ATA host, initializes controller state with `sata_fsl_init_controller()`, activates the host, and then creates two sysfs attributes for interrupt coalescing and RX watermark tuning. Per-port startup allocates a coherent memory block containing the command header table and command descriptor array, writes the CHBA register, and brings the controller online with PHY reset. `sata_fsl_qc_prep()` converts each libata command into a host descriptor/FIS/PRDT format, while `sata_fsl_qc_issue()` writes the PMP selector and sets the command queue bit. Completions arrive through `sata_fsl_interrupt()` and `sata_fsl_host_intr()`, which inspect controller status, command-complete masks, and SError, then complete queued commands or delegate to `sata_fsl_error_intr()`. Reset logic is controller-specific: hardreset explicitly offlines/onlines the controller and waits for PHY/signature events; softreset uses slot 0 to emit SRST control FIS sequences.

## Dependencies
- Platform-device and Open Firmware APIs.
- libata PMP and NCQ support, including `sata_pmp_error_handler`.
- Coherent DMA memory allocation.
- Architecture MMIO accessors from `<asm/io.h>`.
- sysfs device-attribute creation/removal.

## Integration points
- Registered as platform driver `fsl-sata` with OF matches `fsl,pq-sata` and `fsl,pq-sata-v2`.
- Uses `ATA_NCQ_SHT_QD("sata_fsl", SATA_FSL_QUEUE_DEPTH)` and host flags enabling SATA, PMP, NCQ, async notification, and no log page.
- Exposes runtime tuning through sysfs files `intr_coalescing` and `rx_watermark`.
- Resume path reinitializes the controller and restores the CHBA register before `ata_host_resume()`.

## Risks
- The controller uses a fully custom descriptor pipeline, so PRDT packing, snoop flags, or tag accounting bugs can corrupt transfers.
- Error handling has several controller-specific special cases, including a data-length mismatch erratum for ATAPI.
- `sata_fsl_probe()` does not store the return value from `ata_host_activate()`, so activation failure could be mishandled before later sysfs setup.
- The code mixes NCQ, PMP, and custom reset/error flows, increasing the chance of corner-case regressions.

## Test/build signals
- Platform/OF driver with explicit sysfs knobs and PM suspend/resume support.
- Supports queue depth 16, `ATA_UDMA6`, and up to 63 PRD entries with one indirect extension scheme.
- Distinct compatible handling for `fsl,pq-sata-v2` vs older variants signals hardware-version-dependent behavior.
