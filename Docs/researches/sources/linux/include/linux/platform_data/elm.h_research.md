# Research: sources/linux/include/linux/platform_data/elm.h

## Purpose
This header defines the platform API for TI's BCH Error Location Module. It lets NAND BCH code configure the ELM hardware and decode ECC syndromes into bit-error locations.

## Important APIs/data structures
- `enum bch_ecc` selects BCH4, BCH8, or BCH16 modes.
- `ERROR_VECTOR_MAX` documents support for eight error-syndrome vectors.
- `struct elm_errorvec` records whether an error was reported, whether it was uncorrectable, the correctable error count, and up to 16 error locations.
- `elm_decode_bch_error_page()` decodes calculated ECC into error vectors when OMAP BCH NAND support is enabled.
- `elm_config()` configures BCH type, step count, step size, and syndrome size; disabled builds return `-ENOSYS` through an inline stub.

## Control flow
NAND code configures the ELM for the desired BCH geometry, computes ECC syndromes for a page, calls the decode function, and then uses the returned error vectors to correct data or report uncorrectable sectors.

## Dependencies
The active API is gated by `CONFIG_MTD_NAND_OMAP_BCH`. Disabled builds provide no-op/error inline stubs, and the signatures depend on `struct device` and Linux error constants.

## Integration points
OMAP NAND BCH drivers are the main consumers. The ELM device is addressed through a `struct device *`, while NAND correction logic consumes `struct elm_errorvec` results.

## Risks
ECC geometry parameters must match NAND layout exactly. Disabled configuration silently compiles callers but `elm_config()` fails at runtime with `-ENOSYS`. Error-location array size is fixed for BCH16-class correction.

## Test/build signals
Build both enabled and disabled BCH NAND configurations. Runtime signals include successful ELM configuration, correctable error location reporting, and expected uncorrectable-error behavior under injected ECC failures.
