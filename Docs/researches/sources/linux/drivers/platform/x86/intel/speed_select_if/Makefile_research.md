# Research: sources/linux/drivers/platform/x86/intel/speed_select_if/Makefile

## Purpose
Builds Intel Speed Select Technology interface modules from the local source files based on Kconfig selections.

## Important APIs/Data Structures
Adds `isst_if_common.o`, `isst_if_mmio.o`, `isst_if_mbox_pci.o`, and `isst_if_mbox_msr.o` for `CONFIG_INTEL_SPEED_SELECT_INTERFACE`. Adds `isst_tpmi_core.o` and `isst_tpmi.o` for `CONFIG_INTEL_SPEED_SELECT_TPMI`.

## Control Flow
There is no runtime flow. Kbuild evaluates the `obj-$(CONFIG_...)` lines and compiles each selected file as its own module/object according to the parent build mode.

## Dependencies
Depends on symbols defined in the local Kconfig and on exported internal symbols between common, transport, and TPMI modules.

## Integration Points
The common character device module is built alongside legacy MMIO/mailbox transports. TPMI core and the TPMI auxiliary wrapper are split so the wrapper can register the auxiliary driver while the core provides shared SST TPMI logic.

## Risks
Object files are separate rather than linked into one composite module, so symbol exports/imports and load ordering matter. Enabling only TPMI via selection must still satisfy dependencies from the TPMI core to TPMI power-domain helpers.

## Test/Build Signals
Build output should include the selected `isst_*` objects. Missing exports will show as modpost or module load failures.
