# Research: sources/linux/drivers/pinctrl/sophgo/Makefile

## Purpose

This Makefile maps Sophgo pinctrl Kconfig symbols to kernel objects. It builds the shared Sophgo pinctrl support object, conditionally adds shared operation implementations, and compiles per-SoC platform-driver objects.

## Important APIs/Data Structures

- `obj-$(CONFIG_PINCTRL_SOPHGO_COMMON) += pinctrl-sophgo.o` creates the composite common object.
- `pinctrl-sophgo-objs += pinctrl-sophgo-common.o` always includes the common implementation when the composite object is selected.
- `pinctrl-sophgo-$(CONFIG_PINCTRL_SOPHGO_CV18XX_OPS) += pinctrl-cv18xx.o` conditionally links CV18xx shared operations into the common object.
- `pinctrl-sophgo-$(CONFIG_PINCTRL_SOPHGO_SG2042_OPS) += pinctrl-sg2042-ops.o` conditionally links SG2042 shared operations.
- Per-SoC object lines build `pinctrl-cv1800b.o`, `pinctrl-cv1812h.o`, `pinctrl-sg2000.o`, `pinctrl-sg2002.o`, `pinctrl-sg2042.o`, and `pinctrl-sg2044.o`.

## Control Flow

- Kconfig selection determines which `CONFIG_PINCTRL_SOPHGO_*` variables are `y`, `m`, or unset.
- The kernel build includes `pinctrl-sophgo.o` when the common symbol is selected.
- Shared operation object inclusion follows the hidden ops symbols selected by per-SoC options.
- Per-SoC files are built independently according to their visible tristate symbols and link against shared data/functions from the common Sophgo object.

## Dependencies

- Depends on the Kconfig symbols declared in the Sophgo Kconfig file.
- Relies on the implementation files named here existing in the same directory.
- Relies on kernel kbuild composite-object semantics for `pinctrl-sophgo-objs` and `pinctrl-sophgo-*`.

## Integration Points

- The Makefile is the build bridge between visible SoC Kconfig choices and driver source files such as `pinctrl-cv1800b.c`.
- Shared CV18xx and SG2042 operation objects are compiled into the common Sophgo object, not into each per-SoC object.
- Module builds produce one common Sophgo module plus per-SoC modules according to selected tristate values.

## Risks

- If a SoC Kconfig option selects the wrong hidden ops symbol, the composite object will omit required shared functions or include unused ones.
- Adding a new SoC requires synchronized Kconfig and Makefile edits; doing only one side leaves the option unbuildable or invisible.
- Composite-object linkage means symbol visibility between common and ops objects must be correct for both built-in and module configurations.

## Test/Build Signals

- Build signal: `CONFIG_PINCTRL_SOPHGO_COMMON=y` or `m` should produce `pinctrl-sophgo.o` containing `pinctrl-sophgo-common.o`.
- CV18xx signal: selecting CV1800B/CV1812H/SG2000/SG2002 should include `pinctrl-cv18xx.o` in the common object and build the chosen per-SoC object.
- SG2042 signal: selecting SG2042 or SG2044 should include `pinctrl-sg2042-ops.o` in the common object and build the chosen per-SoC object.
- Module signal: per-SoC modules named in Kconfig help should be generated when their tristate option is set to `m`.
