# Research: sources/linux/drivers/crypto/Makefile

## Purpose
Kbuild dispatcher for hardware crypto drivers. It maps `CONFIG_CRYPTO_DEV_*` symbols to subdirectories or objects, including the Allwinner subtree.

## Important APIs/Data Structures
- `obj-$(CONFIG_CRYPTO_DEV_ALLWINNER) += allwinner/`
- Many sibling assignments for other vendors and common build-order comments, such as the Atmel `__init` ordering note.

## Control Flow
No runtime flow. During the build, Kbuild evaluates enabled config symbols and includes the corresponding objects or subdirectories.

## Dependencies
Depends on the symbols defined in `drivers/crypto/Kconfig` and included vendor Kconfig fragments.

## Integration Points
This file is the build bridge from `CONFIG_CRYPTO_DEV_ALLWINNER` to `drivers/crypto/allwinner/Makefile`, which then fans out to `sun4i-ss` and `sun8i-ce`.

## Risks
Incorrect object routing here can silently drop a whole vendor subtree from the build. Ordering comments matter for specific families, so maintenance changes should preserve any required sequencing semantics.

## Test/Build Signals
Build artifacts are the signal: enabling `CONFIG_CRYPTO_DEV_ALLWINNER` should cause the `allwinner/` subtree to compile. `make V=1` or object lists can confirm inclusion.
