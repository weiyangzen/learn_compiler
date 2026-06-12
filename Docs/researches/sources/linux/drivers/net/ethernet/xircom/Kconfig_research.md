# Research: sources/linux/drivers/net/ethernet/xircom/Kconfig

## Purpose
This Kconfig fragment adds the Xircom Ethernet vendor menu and the 16-bit PCMCIA Xircom driver option. It gates whether Xircom-specific prompts appear and controls compilation of the `xirc2ps_cs` PCMCIA Ethernet module.

## Important APIs and Data Structures
- `config NET_VENDOR_XIRCOM` is a boolean vendor menu, defaults to `y`, and depends on `PCMCIA`.
- `config PCMCIA_XIRC2PS` is a tristate driver option for Xircom 16-bit PCMCIA Ethernet/Fast Ethernet cards.
- The driver option depends on both `PCMCIA` and `HAS_IOPORT`, matching the source file's use of PCMCIA core APIs and inb/outb I/O-port accesses.

## Control Flow
When `NET_VENDOR_XIRCOM` is enabled, Kconfig exposes the `PCMCIA_XIRC2PS` prompt. If the driver option is set to `m`, Kbuild will produce `xirc2ps_cs.ko`; if set to `y`, the object is linked built-in. If the vendor symbol is disabled, the driver prompt is skipped.

## Dependencies
The fragment depends on the global networking Ethernet vendor hierarchy to source it and on PCMCIA support being available. `HAS_IOPORT` prevents the driver from being offered on architectures that cannot satisfy its port-I/O register access model.

## Integration Points
The symbol `CONFIG_PCMCIA_XIRC2PS` is consumed by the sibling Makefile to build `xirc2ps_cs.o`. The user-visible help text names the module `xirc2ps_cs`, matching the driver registration name and module metadata in `xirc2ps_cs.c`.

## Risks
The vendor option defaults to enabled whenever PCMCIA is enabled, but the actual driver defaults to off unless selected by the user. Any dependency drift between Kconfig and the driver's actual use of PCMCIA or I/O-port APIs could create build failures on unsupported architectures.

## Test and Build Signals
Configuration tests should verify that the Xircom menu appears only with `PCMCIA`, that `PCMCIA_XIRC2PS` is hidden without `HAS_IOPORT`, and that `m` builds a module named `xirc2ps_cs`. No runtime test is attached to this file directly; its signal is the selected Kconfig symbol and resulting object linkage.
