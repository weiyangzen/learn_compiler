# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/ch_ktls/Makefile

## Purpose

This Makefile builds the Chelsio kernel TLS device-offload module. It provides the cxgb4 include path and maps `CONFIG_CHELSIO_TLS_DEVICE` to the `ch_ktls` module built from `chcr_ktls.o`.

## Important APIs and Data Structures

- `ccflags-y := -I $(srctree)/drivers/net/ethernet/chelsio/cxgb4` adds Chelsio Ethernet driver headers to the include path.
- `obj-$(CONFIG_CHELSIO_TLS_DEVICE) += ch_ktls.o` controls whether the KTLS module is built.
- `ch_ktls-objs := chcr_ktls.o` lists the implementation object linked into the module.

## Control Flow

When `CONFIG_CHELSIO_TLS_DEVICE` is `y` or `m`, kbuild compiles `chcr_ktls.c` and links it into `ch_ktls.o`. When the symbol is unset, no object from this directory is built. The Makefile has no runtime behavior.

## Dependencies

The build depends on the Kconfig symbol from `inline_crypto/Kconfig`, which itself depends on `CHELSIO_T4`, `TLS`, and `TLS_DEVICE` and selects `CRYPTO_LIB_AES`. Compilation depends on cxgb4 headers being available through the configured include path.

## Integration Points

- Selected by the top-level `inline_crypto/Makefile`.
- Produces the `ch_ktls` module described by the Kconfig help text.
- Shares Chelsio Ethernet queue, CPL, and hardware definitions with the base cxgb4 driver.

## Risks

- If `chcr_ktls.c` gains dependencies on Chelsio crypto headers outside cxgb4, this Makefile may need additional include paths.
- Missing updates to `ch_ktls-objs` would exclude new implementation files from the module.
- Disabled-by-config paths can hide compile breakage unless KTLS build configurations are tested.

## Test and Build Signals

Build signals include successful `CONFIG_CHELSIO_TLS_DEVICE=y` and `=m` builds and correct production of `ch_ktls.o`/`ch_ktls.ko`. Disabling the symbol should skip this directory. Modpost should report no unresolved cxgb4 or TLS-device symbols.
