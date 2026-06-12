# Research: sources/linux/drivers/dpll/Makefile

## Purpose
- Declares how the generic DPLL subsystem objects and vendor driver subdirectories are assembled by kbuild.
- Maps `CONFIG_DPLL` to the shared `dpll.o` composite object and `CONFIG_ZL3073X` to the vendor-specific subtree.

## Important APIs/Data Structures
- `obj-$(CONFIG_DPLL) += dpll.o` creates the aggregate DPLL subsystem object when the base subsystem symbol is enabled.
- `dpll-y += dpll_core.o`, `dpll_netlink.o`, and `dpll_nl.o` define the constituent translation units linked into `dpll.o`.
- `obj-$(CONFIG_ZL3073X) += zl3073x/` delegates build control of the vendor driver family to the nested directory.

## Control Flow
- During kbuild evaluation, `CONFIG_DPLL=y/m` causes the core subsystem object to be built from the three listed object files.
- If `CONFIG_ZL3073X` is enabled, the nested `drivers/dpll/zl3073x/Makefile` is also evaluated and linked into the kernel or module set.
- No runtime behavior exists here; all effect is via build graph composition.

## Dependencies
- Depends on matching Kconfig symbols from `drivers/dpll/Kconfig` and the vendor subtree.
- Assumes `dpll_core.c`, `dpll_netlink.c`, `dpll_nl.c`, and the `zl3073x` directory stay in sync with these object declarations.

## Integration Points
- This file is the build-system counterpart to the top-level DPLL Kconfig menu.
- It couples the core subsystem to its generic netlink support, meaning `dpll_core.c` is not built standalone.
- It is also the hook that lets vendor drivers coexist with the shared subsystem core.

## Risks
- Incorrect object lists here would surface as missing-symbol link failures or silent exclusion of subsystem pieces even if the source files still compile independently.
- The aggregated `dpll.o` means refactors that move code between source files require synchronized updates here.

## Test/Build Signals
- Primary signal is successful build/link output when `CONFIG_DPLL` and optionally `CONFIG_ZL3073X` are enabled.
- Any unresolved symbol involving DPLL netlink or core registration paths points back to this composition file.
