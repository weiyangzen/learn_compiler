# Research: sources/linux/drivers/mtd/nand/ecc.c

## Purpose

This file implements the generic NAND ECC engine abstraction. It dispatches ECC engine lifecycle and I/O hooks, defines default OOB layouts, parses ECC device-tree properties, compares configured strength with NAND requirements, provides request-tweaking helpers, and manages on-host hardware ECC engine registration and lookup.

## Important APIs/Data Structures

- Dispatch helpers: `nand_ecc_init_ctx`, `nand_ecc_cleanup_ctx`, `nand_ecc_prepare_io_req`, and `nand_ecc_finish_io_req`.
- OOB layout providers: `nand_get_small_page_ooblayout`, `nand_get_large_page_ooblayout`, and `nand_get_large_page_hamming_ooblayout`.
- Device-tree parser: `of_get_nand_ecc_user_config`.
- Strength checker: `nand_ecc_is_strong_enough`.
- Request-tweaking helpers: `nand_ecc_init_req_tweaking`, `nand_ecc_tweak_req`, `nand_ecc_restore_req`, and `nand_ecc_cleanup_req_tweaking`.
- Engine selectors/registry: `nand_ecc_get_sw_engine`, `nand_ecc_get_on_die_hw_engine`, `nand_ecc_register_on_host_hw_engine`, `nand_ecc_get_on_host_hw_engine`, and `nand_ecc_put_on_host_hw_engine`.

## Control Flow

- The generic dispatch helpers check whether an engine and corresponding operation exist, then call the engine implementation.
- Default OOB layout callbacks describe ECC and free regions for small-page NAND, generic large-page NAND, and legacy large-page Hamming layouts.
- Device-tree parsing reads `nand-no-ecc-engine`, `nand-use-soft-ecc-engine`, `nand-ecc-engine`, `nand-ecc-placement`, `nand-ecc-algo`, `nand-ecc-step-size`, `nand-ecc-strength`, and `nand-ecc-maximize`.
- Strength validation compares corrected bits per page and per-step absolute strength against NAND datasheet requirements.
- Request tweaking saves the original request, substitutes full-page/OOB bounce buffers when the request is partial, copies write data into those buffers, and restores read data and the original request during finish.
- On-host hardware engines are stored in a global list; lookup follows the NAND node's `nand-ecc-engine` phandle and returns `-EPROBE_DEFER` until the engine device and registration are ready.

## Dependencies

- Depends on generic NAND types from `<linux/mtd/nand.h>`, OF/platform helpers, module support, and memory allocation.
- Software engine selection depends on Hamming and BCH providers.
- On-host registry users include hardware ECC drivers such as Macronix and Realtek.

## Integration Points

- `core.c` calls these helpers during ECC engine initialization and cleanup.
- ECC engines call request-tweaking helpers to force full-page/OOB coverage when their algorithms require complete context.
- Device-tree bindings drive engine type, algorithm, placement, strength, and step-size selection.
- Host controllers can use `nand_ecc_get_engine_dev` when the phandle points to a separate ECC engine device.

## Risks

- Engine registration duplicate detection checks the list before taking the mutex, so concurrent registration would deserve scrutiny.
- Request tweaking changes pointers inside `struct nand_page_io_req`; missing restore can leak bounce-buffer semantics to callers.
- Strength checks pass when requirement or configuration step size is zero, which may hide incomplete capability data.
- On-host engine lookup returns `NULL` when the registry is empty and `-EPROBE_DEFER` when the phandle device exists but has not registered, so callers must handle both carefully.
- The source snapshot contains a malformed duplicated brace in the large-page free OOB layout area, which is a build-risk signal for this copy.

## Test/Build Signals

- Build signal: `CONFIG_MTD_NAND_ECC` should include this file in `nandcore.o`.
- Parsing signal: OF tests should cover all supported ECC properties and invalid strings.
- Request signal: partial read/write requests should be bounced and restored without data loss.
- Registry signal: hardware ECC probe ordering should exercise `-EPROBE_DEFER`, successful lookup, and `put_device` release.
