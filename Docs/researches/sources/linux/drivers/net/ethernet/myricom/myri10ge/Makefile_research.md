# Research: sources/linux/drivers/net/ethernet/myricom/myri10ge/Makefile

## Purpose

This Makefile builds the Myricom Myri-10G Ethernet driver object.

## Important APIs/data structures

- `obj-$(CONFIG_MYRI10GE) += myri10ge.o` declares the module/built-in object.

## Control flow

- Kbuild compiles `myri10ge.c` into `myri10ge.o` when `CONFIG_MYRI10GE` is enabled.
- No multi-object composition is needed because the driver implementation is contained in one C file plus headers.

## Dependencies

- Depends on parent directory dispatch and `CONFIG_MYRI10GE`.
- Depends on `myri10ge.c`, `myri10ge_mcp.h`, and `myri10ge_mcp_gen_header.h`.

## Integration points

- Produces the module named in Kconfig help.
- Conditional code inside `myri10ge.c` handles optional DCA support rather than adding extra objects here.

## Risks

- Adding new C files later requires changing this Makefile.
- Since the driver is monolithic, compile failures in unrelated features affect the whole module.

## Test/build signals

- `CONFIG_MYRI10GE=m` should produce `myri10ge.ko`.
- `CONFIG_MYRI10GE=y` should link the driver built-in.
