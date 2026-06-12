# Research: sources/linux/drivers/media/rc/keymaps/Makefile

## Purpose
`sources/linux/drivers/media/rc/keymaps/Makefile` is the kbuild object list for Linux media rc-core keymap modules. It maps the `CONFIG_RC_MAP` Kconfig value to a large alphabetically maintained list of `rc-*.o` keymap objects.

## Important APIs/Data Structures
- `obj-$(CONFIG_RC_MAP) += ...` is the central kbuild declaration; every object listed under it is compiled when the keymap option is enabled.
- The comment requests alphabetical sorting by directory/file name using `LC_ALL=C sort Makefile` style ordering.
- This file lists 138 keymap objects overall; 82 of the current worker's listed keymap sources are present in this object list.
- Worker-subset cross-check: missing from this Makefile list among the listed sources: `rc-cec`.

## Control Flow
- kbuild expands `obj-y` or `obj-m` depending on `CONFIG_RC_MAP`; with the option disabled, the list contributes no objects.
- Each object corresponds to a C file that either registers an rc-core map at module load or, for special cases such as CEC, is integrated through surrounding build logic.
- There is no runtime logic in the Makefile; its effect is build graph construction.

## Dependencies
- Consumes `CONFIG_RC_MAP` from `Kconfig` in the same directory.
- Depends on each listed `rc-*.c` source providing compatible module/init symbols and including rc-core map headers.
- The broader media build system decides whether these objects are linked built-in or emitted as modules.

## Integration Points
- Adding a new keymap source requires adding its object here under `obj-$(CONFIG_RC_MAP)` unless another build path owns it.
- Drivers that set `rc_dev->map_name` depend on the corresponding object being built or on userspace loading an equivalent map.
- Maintainers use the alphabetical order constraint to reduce merge conflicts and make omissions visible.

## Risks
- A source file can compile locally but never be built if its `.o` entry is missing here.
- Misordering is not a functional bug but increases maintenance friction and can hide duplicate or omitted entries.
- Because all listed objects are gated by one option, enabling `RC_MAP` has broad build impact across many small keymap modules.

## Test/Build Signals
- `make` with `CONFIG_RC_MAP=y` or `m` should visit every object named in this list.
- Static checks can compare `rc-*.c` files against `rc-*.o` entries to catch missing build integration.
- The current worker subset has 82 matching object entries and 1 missing entries, based only on the listed source files.
