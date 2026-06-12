# Research: sources/linux/drivers/net/ethernet/myricom/Makefile

## Purpose

This vendor Makefile dispatches Myricom Ethernet builds into the `myri10ge` subdirectory when `CONFIG_MYRI10GE` is enabled.

## Important APIs/data structures

- `obj-$(CONFIG_MYRI10GE) += myri10ge/` is the only build rule.

## Control flow

- Kbuild evaluates `CONFIG_MYRI10GE`.
- If enabled, it descends into `myricom/myri10ge/`.

## Dependencies

- Depends on the Myricom Kconfig symbol and child Makefile.
- Relies on standard Kbuild subdirectory recursion semantics.

## Integration points

- Connects the vendor directory to the concrete Myri-10G driver.
- Supports built-in or module builds through the tristate symbol.

## Risks

- A symbol or directory mismatch would omit the driver from builds.
- This file does not list objects directly; link composition is delegated to the child Makefile.

## Test/build signals

- With `CONFIG_MYRI10GE` enabled, Kbuild should enter the `myri10ge/` directory.
- With the symbol disabled, no Myricom driver objects should be produced.
