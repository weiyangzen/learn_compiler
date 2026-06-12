# Research: sources/linux/drivers/net/ethernet/brocade/Makefile

## Purpose
This Makefile links the Brocade/QLogic Ethernet vendor directory into the kernel build. It delegates compilation to the BNA subdirectory when the BNA driver configuration symbol is enabled.

## Important APIs/data structures
- `obj-$(CONFIG_BNA) += bna/` is the sole build rule.
- The rule makes the `bna/` directory conditional on the tristate `CONFIG_BNA` symbol.

## Control flow
Build flow is handled by Kbuild. When `CONFIG_BNA=y`, the BNA objects are built into the kernel. When `CONFIG_BNA=m`, the subdirectory builds the BNA module. When unset, this directory contributes no Brocade objects.

## Dependencies
The file depends on the Kconfig symbol declared in `drivers/net/ethernet/brocade/bna/Kconfig` and on Kbuild's standard `obj-*` semantics.

## Integration points
It connects the vendor-level Ethernet Makefile to the BNA driver implementation under `drivers/net/ethernet/brocade/bna/`. It is the build counterpart to the vendor Kconfig source line.

## Risks
Because the rule is only keyed on `CONFIG_BNA`, a symbol rename or missing Kconfig source would silently skip the driver. Adding more Brocade drivers would require separate entries so this rule does not become an accidental catch-all.

## Test/build signals
Useful signals are `make drivers/net/ethernet/brocade/` or full kernel builds with `CONFIG_BNA=m/y`, verifying that Kbuild descends into `bna/` and produces either `bna.o` built-in content or `bna.ko`.
