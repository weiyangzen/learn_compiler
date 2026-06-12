# Research: sources/linux/drivers/pinctrl/vt8500/Kconfig

## Purpose
This Kconfig fragment defines pinctrl options for VIA/Wondermedia VT8500-family SoCs. It gates the options under `ARCH_VT8500`, defines a hidden common WMT pinctrl symbol, and exposes per-SoC pin controller choices.

## Important APIs/Data Structures
`PINCTRL_WMT` is the hidden common option. It selects `PINMUX` and `GENERIC_PINCONF`, which are required by the shared WMT pinctrl implementation.

Visible boolean options are `PINCTRL_VT8500`, `PINCTRL_WM8505`, `PINCTRL_WM8650`, `PINCTRL_WM8750`, and `PINCTRL_WM8850`. Each selects `PINCTRL_WMT`. The first three depend on `ARCH_WM8505`; WM8750 and WM8850 depend on their matching architecture symbols.

## Control Flow
At configuration time, the `if ARCH_VT8500` block controls whether these options are available. Selecting any SoC driver selects the hidden common support, which causes the shared WMT object and the selected SoC data object to be built by the local Makefile.

## Dependencies
The fragment depends on architecture symbols to limit normal builds to relevant ARM platforms. It depends on the shared WMT code to provide the runtime operations for each per-SoC data file.

## Integration Points
The local Makefile maps these Kconfig symbols to `pinctrl-wmt.o` and the per-SoC objects. The per-SoC C files call `wmt_pinctrl_probe()`, so the `select PINCTRL_WMT` relationship is a required integration guarantee.

## Risks
The whole block is hidden unless `ARCH_VT8500` is true, which limits generic compile-test coverage from this fragment alone. If a future SoC option is added without selecting `PINCTRL_WMT`, the resulting object can fail to link. The architecture dependencies also encode historical SoC family relationships that should be checked before moving options.

## Test/Build Signals
Configuration checks should verify that each visible SoC option selects `PINCTRL_WMT`. Build checks should compile each per-SoC object together with `pinctrl-wmt.o` under its architecture dependency and confirm generic pinconf/pinmux dependencies are selected.
