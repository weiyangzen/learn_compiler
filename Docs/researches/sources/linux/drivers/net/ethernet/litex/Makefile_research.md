# Research: sources/linux/drivers/net/ethernet/litex/Makefile

## Purpose
This Makefile connects the LiteX Ethernet Kconfig symbol to the LiteEth driver object. It is the local build rule for the LiteX network device directory.

## Important APIs/Data Structures
- `obj-$(CONFIG_LITEX_LITEETH) += litex_liteeth.o` is the only build rule.
- The object name corresponds to `litex_liteeth.c`.

## Control Flow
Kbuild expands `obj-y` or `obj-m` based on the value of `CONFIG_LITEX_LITEETH`. If the symbol is disabled, no object from this directory is emitted. If built in or modular, `litex_liteeth.o` is compiled and linked accordingly.

## Dependencies
- Depends on Kbuild variable expansion and the `CONFIG_LITEX_LITEETH` symbol defined in the local Kconfig.
- Depends on the parent Ethernet Makefile descending into `litex/` when the LiteX vendor gate is active.

## Integration Points
- Bridges `sources/linux/drivers/net/ethernet/litex/Kconfig` to `sources/linux/drivers/net/ethernet/litex/litex_liteeth.c`.
- Module/built-in behavior follows the tristate selected for `LITEX_LITEETH`.

## Risks
- Any source rename must update this object rule or the driver will silently stop building.
- Additional LiteX drivers would need explicit object rules here and Kconfig symbols beside `LITEX_LITEETH`.

## Test/Build Signals
- With `CONFIG_LITEX_LITEETH=y`, Kbuild should include `litex_liteeth.o` in built-in objects.
- With `CONFIG_LITEX_LITEETH=m`, Kbuild should produce the LiteEth module object.
- With the symbol unset, this Makefile should not add any driver object.
