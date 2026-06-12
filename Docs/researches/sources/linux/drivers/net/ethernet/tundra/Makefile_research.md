# Research: sources/linux/drivers/net/ethernet/tundra/Makefile

## Purpose
- Provides the build rule for Tundra Ethernet drivers in this directory.
- Connects the `CONFIG_TSI108_ETH` Kconfig symbol to compilation of the TSI108 Ethernet driver object.

## Important APIs/Data Structures
- `obj-$(CONFIG_TSI108_ETH) += tsi108_eth.o` is the sole build directive.
- Standard kernel `obj-*` semantics build the object into vmlinux for `y`, as a module for `m`, and omit it for unset.

## Control Flow
- Kbuild evaluates `CONFIG_TSI108_ETH` after Kconfig selection.
- When enabled, `tsi108_eth.c` is compiled into `tsi108_eth.o`; module metadata inside the C file supplies author, description, license, and platform alias.

## Dependencies
- Depends on `sources/linux/drivers/net/ethernet/tundra/Kconfig` defining `CONFIG_TSI108_ETH`.
- Depends on the local source file `tsi108_eth.c` and its header `tsi108_eth.h` being present and compilable under the selected architecture/platform.

## Integration Points
- Integrates this vendor subdirectory into the broader kernel networking build through parent Makefiles.
- Produces the module name documented in Kconfig: `tsi108_eth`.

## Risks
- Any source rename, object split, or additional source file would require this Makefile to be updated.
- Since only one object is listed, helper code cannot be compiled separately unless added here.
- If Kconfig dependencies are loosened, this rule may attempt to compile platform-specific code on unsupported architectures.

## Test/Build Signals
- `CONFIG_TSI108_ETH=m` should produce `drivers/net/ethernet/tundra/tsi108_eth.ko`.
- `CONFIG_TSI108_ETH=y` should include `tsi108_eth.o` in the built-in objects for this directory.
- A disabled symbol should leave the directory with no compiled Tundra driver objects.
