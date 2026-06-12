# Research: sources/linux/drivers/crypto/hisilicon/zip/zip.h

## Purpose
This header defines the shared ZIP driver interface between the ZIP PCI/core layer, ZIP crypto layer, and DAE support layer. It contains the hardware SQE layout, common device/DFX structures, capability enum values, and cross-file function prototypes.

## Important APIs/Data Structures
- `struct hisi_zip` wraps a `struct hisi_qm` plus ZIP-specific control and debug state.
- `struct hisi_zip_dfx` holds the main compression-path counters exposed through debugfs.
- `struct hisi_zip_sqe` defines the ZIP submission queue entry layout, including consumed/produced lengths, request metadata words, source/destination addresses, and two alternative tag locations.
- `enum hisi_zip_error_type` currently names `HZIP_NC_ERR`, a negative compression status treated specially by the completion path.
- `enum zip_cap_table_type` defines the indices used to interpret ZIP capability-table entries.
- Prototypes such as `zip_create_qps()`, `hisi_zip_register_to_crypto()`, `hisi_dae_set_user_domain()`, and `hisi_dae_get_err_result()` are the cross-file contracts binding `zip_main.c`, `zip_crypto.c`, and `dae_main.c`.

## Control Flow
- There is no executable control flow in the header. Its role is to standardize the data and function contracts that the runtime files use.
- The SQE field layout directly drives `zip_crypto.c`, which zeroes the structure, fills request metadata, and submits it to hardware.

## Dependencies
- Depends on Linux list APIs and the HiSilicon accelerator queue-manager header.
- Semantically depends on the ZIP hardware descriptor format matching the plain `u32` word layout defined here.
- Consumed by all listed ZIP source files.

## Integration Points
- `zip_crypto.c` consumes `struct hisi_zip_sqe`, `struct hisi_zip`, and error/status definitions.
- `zip_main.c` consumes the capability enum, device structure, and registration prototypes.
- `dae_main.c` includes this header for shared QM typing and public helper declarations.

## Risks
- The descriptor is defined as a sequence of raw words rather than typed bitfields, so all field packing depends on helper macros in `zip_crypto.c` matching this layout.
- Capability enum ordering is part of the ABI between the ZIP capability-table arrays and the code that indexes them; reordering would misread hardware capabilities.
- `struct hisi_zip` is a cross-file ownership object. Changes to its fields affect probe, debugfs, and crypto request paths simultaneously.

## Test/Build Signals
- Build correctness is visible when all ZIP source files compile against the same type and prototype set.
- Runtime correctness is inferred from ZIP request completion and debugfs behavior; a mismatched `struct hisi_zip_sqe` layout would surface as bad compression status or DMA/address parse errors.

