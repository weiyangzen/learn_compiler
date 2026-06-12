# Research: sources/linux/drivers/mtd/nand/raw/omap_elm.c

## Purpose

`omap_elm.c` implements the TI OMAP Error Location Module (ELM) platform driver. The ELM is not a NAND controller by itself; it is a BCH error-location accelerator used by NAND/GPMC code after ECC syndromes have been calculated elsewhere. It exposes two exported entry points, `elm_config()` and `elm_decode_bch_error_page()`, so another driver can configure BCH geometry and ask the hardware to locate bit errors for one NAND page.

## Important APIs/Data Structures

- `struct elm_info` is the runtime state: mapped register base, completion, BCH type, ECC step count, syndrome size, and saved suspend/resume register state.
- `struct elm_registers` stores the ELM configuration and syndrome registers across system sleep.
- `elm_config()` validates the ECC step size and number of vectors, programs `ELM_LOCATION_CONFIG`, and stores BCH parameters.
- `elm_decode_bch_error_page()` loads syndrome bytes for all error-reported vectors, starts hardware processing, waits for completion, and fills `struct elm_errorvec` locations/counts.
- `elm_load_syndrome()`, `elm_start_processing()`, and `elm_error_correction()` split the public decode operation into register loading, trigger, and result collection.
- The interrupt handler `elm_isr()` completes `elm_completion` when the page-valid interrupt is raised.

## Control Flow

Probe allocates `struct elm_info`, maps the register resource, requests the IRQ, enables runtime PM, initializes the completion, and stores driver data. A consumer first calls `elm_config()` to set BCH4/BCH8/BCH16 behavior and ECC geometry. For a page decode, the consumer marks error vectors in `err_vec`, then calls `elm_decode_bch_error_page()`. The driver clears/enables page-mode interrupt status, loads per-step syndrome fragments, sets `ELM_SYNDROME_VALID`, waits for the IRQ, disables the interrupt, reads the correction status and error location registers, and clears page-mode state for processed vectors.

Suspend saves core configuration plus BCH-dependent syndrome fragments; resume restores them after runtime PM brings the block back. Removal only disables runtime PM.

## Dependencies

This file depends on platform-device probing, MMIO, IRQ completions, runtime PM, and the public ELM platform data definitions from `linux/platform_data/elm.h` (`enum bch_ecc`, `struct elm_errorvec`, `ERROR_VECTOR_MAX`). It relies on another NAND driver to calculate BCH syndromes and call the exported ELM symbols.

## Integration Points

- Platform binding compatibles are `ti,am3352-elm` and `ti,am64-elm`.
- Exported symbols integrate with OMAP/GPMC NAND ECC code.
- Interrupt completion is the synchronization point between hardware processing and page error-location reporting.
- Runtime PM must keep the ELM clock available while consumers use the exported decode/config APIs.

## Risks

- `elm_config()` rejects chunks larger than the hardware limit and only partially validates high step counts; mismatched consumer geometry will produce wrong correction locations.
- `elm_decode_bch_error_page()` waits without a timeout, so a missing interrupt or dead hardware can block the caller.
- Syndrome loading casts byte arrays to `u32 *`, so callers must provide properly sized ECC buffers and compatible alignment assumptions for the architecture.
- `elm_remove()` does not remove `info->list` from `elm_devices`; the list is not otherwise used in this file, but stale list membership would be risky if future code iterates it.
- PM restore writes `ELM_SYNDROME_VALID` last because it can trigger the hardware FSM; ordering mistakes here would restart stale processing.

## Test/Build Signals

- Build coverage requires `CONFIG_MTD_NAND_OMAP_BCH_BUILD`-style consumers plus this platform driver and OF/platform support.
- Functional signals are successful `elm_config()` from a NAND driver, decode completion interrupts, correct `mtd->ecc_stats` changes in the consumer, and no hangs in BCH error injection tests.
- PM tests should suspend/resume after a configured BCH mode and verify NAND reads still decode correctly.
