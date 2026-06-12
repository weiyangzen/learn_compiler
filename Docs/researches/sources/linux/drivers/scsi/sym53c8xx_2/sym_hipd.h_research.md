# Research: sources/linux/drivers/scsi/sym53c8xx_2/sym_hipd.h

## Purpose
`sym_hipd.h` is the central hardware-independent private header for the Symbios/LSI 53C8XX and 53C1010 SCSI processor driver. It defines queue limits, register access macros, SCRIPTS-visible control blocks, command/status constants, DMA address encoding, allocator interfaces, and the internal driver entry points used by the OS glue and lower-level implementation files.

## Important APIs/Data Structures
- `struct sym_trans` records negotiated transfer parameters: period, offset, width, information-unit mode, double-transition mode, QAS, and renegotiation state.
- `struct sym_tcb`, `struct sym_lcb`, and their header substructures describe target and logical-unit state shared between C code and the SCRIPTS processor.
- `struct sym_ccb` and `struct sym_dsb` are per-command control blocks. They combine SCRIPTS table moves, CDB copies, sense bounce storage, tag information, data-pointer state, and queue links.
- `struct sym_hcb` is the host control block. It holds copied script headers for older chips, firmware addresses, target tables, DMA pool identity, MMIO and RAM addresses, SCSI timing limits, start/done queues, message buffers, CCB queues, abort state, and optional DAC/DMA-map state.
- Register helpers such as `INB()`, `OUTB()`, `OUTL_DSP()`, and `OUTONB_STD()` wrap MMIO access and memory barriers.
- Exported internal methods include `sym_hcb_attach()`, `sym_hcb_free()`, `sym_queue_scsiio()`, `sym_interrupt()`, `sym_abort_scsiio()`, `sym_reset_scsi_bus()`, `sym_reset_scsi_target()`, `sym_get_ccb()`, `sym_free_ccb()`, and `sym_alloc_lcb()`.
- DMA helpers include `sym_build_sge()`, `__sym_calloc_dma()`, `__sym_mfree_dma()`, and `__vtobus()`.

## Control Flow
This header does not execute a driver path directly, but it defines the data layout and contracts used by the execution path. OS-specific glue allocates a `Scsi_Host`, chooses firmware, reads optional NVRAM, and calls `sym_hcb_attach()`. Commands are represented as `sym_ccb` objects, prepared with CDB/data/messaging tables, inserted into the host start queue, and then consumed by the chip's SCRIPTS engine. Interrupt handling decodes host/script status fields in the CCB/HCB, moves CCBs among free, busy, and completion queues, and invokes SCSI mid-layer completion.

The target and LUN lookup layout is optimized for SCRIPTS access: LUN zero has a direct pointer, higher LUNs use optional tables, and fallback bus addresses point to bad-LUN handlers. The CCB header is either used in place by LOAD/STORE-capable chips or copied into global HCB header areas for older chips with limited indirect addressing.

## Dependencies
- Linux kernel MMIO, DMA mask, coherent allocation, GFP, IRQ, SCSI mid-layer, and scatter/gather infrastructure.
- Local Symbios definitions from surrounding `sym53c8xx_2` headers, including chip register layout, firmware table structures, endian conversion helpers, and OS-specific `struct sym_shcb`, `struct sym_stcb`, and `struct sym_slcb` fields.
- Compile-time configuration macros such as `SYM_CONF_MAX_TAG_ORDER`, `SYM_CONF_MAX_TARGET`, `SYM_CONF_MAX_LUN`, `SYM_CONF_GENERIC_SUPPORT`, `SYM_CONF_DMA_ADDRESSING_MODE`, and optional queueing/reordering support.

## Integration Points
- Included by the Symbios driver implementation and glue layers to share the ABI between host code and SCRIPTS firmware.
- `struct sym_hcb` embeds OS glue state while exposing hardware queues and script addresses to the core driver.
- NVRAM setup code writes into `sym_hcb` and `sym_tcb` fields defined here.
- `sym_malloc.c` implements the DMA allocation and virtual-to-bus translation APIs declared here.
- SCSI error handling enters through the declared abort, target reset, and bus reset methods.

## Risks
- Many structures are consumed by the chip SCRIPTS processor, so field order, alignment, endian conversion, and bus-address calculations are correctness-critical.
- Queue and tag constants are capped by page-sized queue memory and maximum tag ordering; changing one macro can silently alter hardware-visible queue capacity.
- DMA addressing has three distinct modes. Incorrect `sym_build_sge()` encoding can corrupt high address bits or select the wrong DMA map segment.
- Older chips without LOAD/STORE support depend on copied header fields in `sym_hcb`; using the wrong `sym_set_script_dp()` path would desynchronize host and script data pointers.
- This snapshot contains repeated declarations in `struct sym_hcb` for `badluntbl`, which is a build-risk signal if not already handled elsewhere in the source set.

## Test/Build Signals
- Compile-time guards reject unsupported target, LUN, tag, and DMA-addressing configurations.
- A successful build requires all `SYM_CONF_*` macros and local firmware/register structures to be provided by the companion Symbios headers.
- Runtime validation requires command issue/completion, disconnect/reselect, negotiation, DMA above and below 4 GB, and error-handler paths on supported 53C8XX or 53C1010 hardware.
- Allocator validation should include `__vtobus()` lookups for offsets inside DMA clusters because SCRIPTS-visible addresses depend on that translation.
