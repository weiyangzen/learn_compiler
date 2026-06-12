# Research: sources/linux/drivers/mtd/nand/ecc-mxic.c

## Purpose

This file implements the Macronix Data Processing Engine hardware ECC driver for NAND devices. It supports both external ECC mode and a pipelined/mapping mode used by host controllers.

## Important APIs/Data Structures

- `struct mxic_ecc_engine` owns the MMIO registers, optional IRQ, completion, mutex, and two `nand_ecc_engine` instances: external and pipelined.
- `struct mxic_ecc_ctx` stores selected geometry, status bytes, request-tweaking context, enlarged OOB buffer with status slots, scatterlist entries, and active request pointer.
- `mxic_ecc_engine_external_ops` and `mxic_ecc_engine_pipelined_ops` provide `init_ctx`, `cleanup_ctx`, `prepare_io_req`, and `finish_io_req`.
- Exported helpers include `mxic_ecc_get_pipelined_ops`, `mxic_ecc_process_data_pipelined`, `mxic_ecc_get_pipelined_engine`, and `mxic_ecc_put_pipelined_engine`.
- The OF compatible string is `mxicy,nand-ecc-engine-rev3`.

## Control Flow

- Probe maps the DPE register region, disables the engine and interrupts, optionally requests the `ecc-engine` IRQ, initializes the mutex, registers the external on-host ECC engine, and stores driver data.
- Context initialization rejects small-page NAND, installs the MXIC OOB layout, enables interrupt-status bits, chooses a 1 KiB step and a supported strength based on user or NAND requirements, checks that the selected OOB geometry fits, and allocates request-tweaking/OOB-status buffers.
- External writes tweak the request, expand OOB to include status bytes, DMA-map data and OOB, process each step with SDMA, unmap, and copy calculated ECC bytes into the normal OOB layout.
- External reads similarly process each step, extract status bytes, reconstruct OOB without status padding, restore the original request, and count corrected or failed chunks.
- Pipelined mode maps the request and programs SDMA addresses in `prepare`; the host controller triggers processing, and `finish` unmaps, reconstructs read OOB, and reports bitflips.

## Dependencies

- Depends on generic NAND ECC infrastructure, MTD OOB layout APIs, DMA scatterlists, platform/OF helpers, MMIO, optional IRQs, completions, mutexes, and polling.
- Registers with `nand_ecc_register_on_host_hw_engine` for external mode.
- Pipelined consumers must call exported helpers to retrieve and drive the pipelined engine.

## Integration Points

- Device tree connects NAND devices to this ECC engine through `nand-ecc-engine`.
- OOB layout reserves the first two bytes of the first metadata section for bad-block markers and places ECC bytes after metadata for each step.
- On-host generic ECC selection can pick the external engine through `nand_ecc_get_on_host_hw_engine`.
- SPI or raw NAND controllers can use the pipelined engine when the ECC block is part of their data path.

## Risks

- OOB reconstruction depends on inserting and removing four status bytes per step without corrupting metadata or bad-block markers.
- DMA mappings are protected by a mutex; missing `finish_io_req` after `prepare_io_req` can leave the mutex locked and DMA mapped.
- Optional IRQ fallback to polling changes timing behavior and timeout coverage.
- Strength selection may downgrade only as far as OOB allows; unsupported geometry returns `-EINVAL`.
- The source snapshot contains duplicated or malformed lines around small-page checks and bit-error counting, which are strong build-risk signals for this copy.

## Test/Build Signals

- Build signal: `CONFIG_MTD_NAND_ECC_MXIC` should include this code in `nandcore.o` and export pipelined helpers.
- Probe signal: missing MMIO should fail; missing IRQ should log polling fallback but continue.
- Runtime signal: external read/write tests should validate ECC-byte placement and status-byte reconstruction.
- Error signal: injected `UNCORR_ERR`, `MAX_CORR_ERR`, and timeout states should update `mtd->ecc_stats` and return `-EBADMSG` or `-ETIMEDOUT`.
