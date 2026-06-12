# Research: sources/linux/drivers/net/ethernet/chelsio/inline_crypto/Makefile

## Purpose

This Makefile connects Chelsio inline crypto Kconfig symbols to the driver subdirectories that implement them. It is the top-level build dispatcher for Chelsio inline TLS, inline IPsec, and KTLS device-offload modules.

## Important APIs and Data Structures

- `obj-$(CONFIG_CRYPTO_DEV_CHELSIO_TLS) += chtls/` builds the Chelsio inline TLS subdirectory when the TLS option is enabled.
- `obj-$(CONFIG_CHELSIO_IPSEC_INLINE) += ch_ipsec/` builds the IPsec XFRM offload subdirectory.
- `obj-$(CONFIG_CHELSIO_TLS_DEVICE) += ch_ktls/` builds the Chelsio kernel TLS device-offload subdirectory.

## Control Flow

Kernel kbuild expands each `obj-$(CONFIG_...)` assignment according to the selected symbol value. A `y` value includes the subdirectory in the built-in object graph; an `m` value builds the subdirectory as module content; an unset value excludes it. This file contains no direct compilation units of its own.

## Dependencies

The Makefile depends on symbols defined in the adjacent `Kconfig`. The selected subdirectories have their own Makefiles and include-path requirements. It also depends on standard kernel kbuild semantics for recursive directory traversal.

## Integration Points

- Integrates Chelsio inline crypto options into the larger `drivers/net/ethernet/chelsio` build.
- Delegates concrete object composition to `chtls/`, `ch_ipsec/`, and `ch_ktls/`.
- Reflects module names described in Kconfig help text through subdirectory Makefile targets.

## Risks

- Symbol/name mismatches between this Makefile and Kconfig would silently omit a driver or try to enter a directory unexpectedly.
- This file assumes the referenced subdirectories are present and have valid Makefiles.
- Because it is purely conditional, build coverage can miss disabled paths unless configuration matrix testing is used.

## Test and Build Signals

Build signals are simple: enabling each config symbol should cause kbuild to descend into the matching subdirectory, while disabling it should skip that directory. Module builds should produce the expected Chelsio inline crypto modules without unresolved symbols from omitted subdirectories.
