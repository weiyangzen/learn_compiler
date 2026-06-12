# Research: sources/linux/drivers/pinctrl/vt8500/Makefile

## Purpose
This Makefile maps VIA/Wondermedia pinctrl Kconfig symbols to kbuild objects.

## Important APIs/Data Structures
`obj-$(CONFIG_PINCTRL_WMT) += pinctrl-wmt.o` builds the shared WMT pinctrl implementation. The remaining object rules build SoC-specific data files: `pinctrl-vt8500.o`, `pinctrl-wm8505.o`, `pinctrl-wm8650.o`, `pinctrl-wm8750.o`, and `pinctrl-wm8850.o`.

## Control Flow
During kbuild, enabled Kconfig symbols expand into object lists. Because each SoC Kconfig option selects `PINCTRL_WMT`, a selected SoC driver is expected to build both the shared implementation and its own data object.

## Dependencies
The object relationships depend on the Kconfig `select PINCTRL_WMT` statements. Every SoC object calls `wmt_pinctrl_probe()` from the common object and includes `pinctrl-wmt.h`.

## Integration Points
The Makefile integrates the vt8500 subdirectory into the broader kernel pinctrl build. It keeps the common implementation separate from SoC tables, allowing each platform driver to share one implementation.

## Risks
Missing or incorrect Kconfig selection would omit `pinctrl-wmt.o` and break linkage. Adding a new SoC file requires both a Kconfig symbol and a matching Makefile object rule. Since the common object is shared, changes in `pinctrl-wmt.o` affect every object listed here.

## Test/Build Signals
Build signals are straightforward: each `CONFIG_PINCTRL_*` option should result in its object being compiled, and any selected SoC option should also compile `pinctrl-wmt.o`. Link success confirms the Makefile and Kconfig dependencies agree.
