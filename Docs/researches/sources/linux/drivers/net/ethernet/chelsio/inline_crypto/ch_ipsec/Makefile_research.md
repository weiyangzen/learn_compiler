# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/ch_ipsec/Makefile

## Purpose

This Makefile builds the Chelsio inline IPsec offload module. It sets the include paths needed for shared Chelsio Ethernet and crypto headers, then maps `CONFIG_CHELSIO_IPSEC_INLINE` to the `ch_ipsec` module built from `chcr_ipsec.o`.

## Important APIs and Data Structures

- `ccflags-y` adds `drivers/net/ethernet/chelsio/cxgb4` and `drivers/crypto/chelsio` to the compiler include search path.
- `obj-$(CONFIG_CHELSIO_IPSEC_INLINE) += ch_ipsec.o` declares the module/built-in object controlled by Kconfig.
- `ch_ipsec-objs := chcr_ipsec.o` defines the composite object contents.

## Control Flow

When `CONFIG_CHELSIO_IPSEC_INLINE` is enabled, kbuild compiles `chcr_ipsec.c` with the specified include paths and links it into `ch_ipsec.o`. If the symbol is disabled, this directory contributes no objects.

## Dependencies

This file depends on the IPsec Kconfig symbol and on headers from the Chelsio cxgb4 network driver and Chelsio crypto driver trees. `chcr_ipsec.c` includes headers such as `cxgb4.h`, `cxgb4_uld.h`, `chcr_core.h`, `chcr_algo.h`, and `chcr_crypto.h`, which are resolved by these include paths.

## Integration Points

- Receives build selection from `inline_crypto/Makefile`.
- Produces the `ch_ipsec` module advertised by Kconfig and initialized by `module_init(ch_ipsec_init)` in `chcr_ipsec.c`.
- Shares low-level hardware and crypto helper definitions with the Chelsio Ethernet and crypto code.

## Risks

- Include-path drift is a primary risk: moving shared Chelsio headers without updating `ccflags-y` will break compilation.
- Additional source files added to the module must be listed in `ch_ipsec-objs`, or they will not be linked.
- Built-in versus module builds can expose different symbol visibility requirements against cxgb4 and crypto components.

## Test and Build Signals

Build signals include successful `CONFIG_CHELSIO_IPSEC_INLINE=y` and `=m` builds, creation of `ch_ipsec.o`/`ch_ipsec.ko` as appropriate, and no unresolved Chelsio ULD or crypto symbols at modpost. A disabled config should skip compilation of `chcr_ipsec.c`.
