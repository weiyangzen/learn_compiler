# Research: sources/linux/drivers/net/wireless/zydas/Makefile

## Purpose
This Makefile connects ZyDAS wireless driver configuration to the kbuild directory traversal. It descends into the `zd1211rw/` subdirectory when the ZD1211RW driver is enabled.

## Important APIs/Data Structures
- `obj-$(CONFIG_ZD1211RW) += zd1211rw/` is the only build rule.
- The rule delegates all actual object composition to `drivers/net/wireless/zydas/zd1211rw/Makefile`.

## Control Flow
During kbuild evaluation, `CONFIG_ZD1211RW=y` builds the child directory into the kernel, `CONFIG_ZD1211RW=m` builds it as a module subtree, and an unset symbol skips the subdirectory.

## Dependencies
- Depends on the child Kconfig symbol `CONFIG_ZD1211RW`.
- Depends on the existence of the `zd1211rw/` subdirectory and its Makefile.
- Parent wireless networking Makefiles must include this vendor directory for the rule to be evaluated.

## Integration Points
- Bridges the vendor directory to the concrete ZD1211RW driver implementation.
- Honors the tristate selected in `zd1211rw/Kconfig`.
- Keeps all per-driver object lists and debug flags localized in the child Makefile.

## Risks
- If `CONFIG_ZD1211RW` is renamed or the child directory is moved, the driver silently stops building from this vendor layer.
- This file contains no fallback rule; all build correctness depends on the child Makefile.
- Directory-level inclusion means any future additional ZyDAS drivers need explicit new rules here.

## Test/Build Signals
- With `CONFIG_ZD1211RW=m`, kbuild should enter `drivers/net/wireless/zydas/zd1211rw/` and produce the `zd1211rw` module.
- With `CONFIG_ZD1211RW` unset, no ZyDAS objects should be built from this directory.
- Build failures after traversal indicate issues in the child Makefile or source files, not this wrapper rule.
