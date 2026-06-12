# Research: sources/linux/drivers/firmware/Makefile

## Purpose

This Makefile maps firmware Kconfig symbols to built objects and descends into firmware-provider subdirectories. It is the top-level build dispatcher for `drivers/firmware`.

## Important APIs/Data Structures

- `obj-$(CONFIG_...) += ...` rules compile firmware drivers such as `arm_scpi.o`, `arm_sdei.o`, `dmi_scan.o`, `raspberrypi.o`, `sysfb.o`, `ti_sci.o`, and others.
- Unconditional `obj-y +=` rules descend into framework or vendor subdirectories such as `arm_ffa/`, `arm_scmi/`, `efi/`, `psci/`, `qcom/`, `tegra/`, and `xilinx/`.
- Conditional subdirectory rule `obj-$(CONFIG_GOOGLE_FIRMWARE) += google/` gates Google firmware drivers.

## Control Flow

- Kbuild evaluates the object list according to selected Kconfig symbols.
- Built-in or module selection is inherited from each `CONFIG_*` value for direct objects.
- Subdirectory Makefiles handle their own symbol-to-object mapping after this file adds them to the traversal.

## Dependencies

- Depends on Kbuild semantics for `obj-y`, `obj-m`, and `obj-$(CONFIG_SYMBOL)` expansion.
- Depends on matching symbols declared in `drivers/firmware/Kconfig` and sourced sub-Kconfigs.
- Depends on object names matching actual source files or generated module object names in the firmware tree.

## Integration Points

- Bridges the top-level firmware Kconfig menu to concrete compilation units.
- Ensures framework subtrees such as Arm FF-A and SCMI are always visited so their internal symbols can decide whether modules are emitted.
- Integrates vendor-specific firmware providers into the kernel build without each one needing a top-level source listing elsewhere.

## Risks

- A mismatch between Kconfig symbols and Makefile rules can create unbuildable selected configs or dead options.
- Unconditional directory traversal is normal, but subdirectory Makefiles must avoid producing objects when their configs are disabled.
- File names containing commas, such as `thead,th1520-aon.o`, require exact spelling to match the source.

## Test/Build Signals

- Build signal: selected firmware configs produce the expected `.o` files or modules.
- Negative build signal: disabling a config should remove its direct object from the build.
- Regression signals include missing-object errors, duplicate object linkage, or selected drivers not appearing in `modules.order` or built-in link lists.
