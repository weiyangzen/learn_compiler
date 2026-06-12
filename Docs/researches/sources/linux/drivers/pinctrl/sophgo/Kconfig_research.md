# Research: sources/linux/drivers/pinctrl/sophgo/Kconfig

## Purpose

This Kconfig file declares the Sophgo pinctrl driver configuration symbols. It defines the common Sophgo pinctrl library, shared operation selectors for CV18xx and SG2042-style controllers, and per-SoC tristate options for CV1800B, CV1812H, SG2000, SG2002, SG2042, and SG2044.

## Important APIs/Data Structures

- `PINCTRL_SOPHGO_COMMON` is a hidden tristate selected by all Sophgo SoC drivers and selects generic pinctrl group, pinmux function, and pinconf helpers.
- `PINCTRL_SOPHGO_CV18XX_OPS` is a hidden bool used to include CV18xx shared operation support.
- `PINCTRL_SOPHGO_SG2042_OPS` is a hidden bool used to include SG2042 shared operation support.
- `PINCTRL_SOPHGO_CV1800B`, `PINCTRL_SOPHGO_CV1812H`, `PINCTRL_SOPHGO_SG2000`, and `PINCTRL_SOPHGO_SG2002` are tristate options gated by `ARCH_SOPHGO || COMPILE_TEST` and `OF`, and select the common driver plus CV18xx ops.
- `PINCTRL_SOPHGO_SG2042` and `PINCTRL_SOPHGO_SG2044` are tristate options with the same architecture/OF dependencies and select the common driver plus SG2042 ops.

## Control Flow

- A user or defconfig selects a per-SoC Sophgo pinctrl option.
- Kconfig enforces the architecture/compile-test and OF dependencies.
- The selected SoC option pulls in `PINCTRL_SOPHGO_COMMON` and the appropriate hidden operation symbol.
- The Makefile uses these symbols to compile the shared common object, shared ops object, and selected SoC wrapper object.

## Dependencies

- Depends on the broader pinctrl Kconfig tree including this file from the Sophgo pinctrl directory.
- Per-SoC drivers depend on Open Firmware support through `depends on OF`.
- Platform builds are expected under `ARCH_SOPHGO`, while `COMPILE_TEST` permits cross-architecture build coverage.
- Selects generic pinctrl helper libraries through `PINCTRL_SOPHGO_COMMON`.

## Integration Points

- The Kconfig symbols directly drive object inclusion in `sources/linux/drivers/pinctrl/sophgo/Makefile`.
- Module names documented in help text correspond to the per-SoC objects such as `pinctrl-cv1800b`.
- Shared operation symbols coordinate whether `pinctrl-cv18xx.o` or `pinctrl-sg2042-ops.o` is linked into the common Sophgo object.

## Risks

- Hidden operation symbols are selected by SoC options; adding a new SoC without the correct select line would compile the wrapper without its shared ops.
- `select` forces generic helper symbols, so dependency mistakes can be less obvious than explicit `depends on` failures.
- All visible SoC options depend on OF; non-DT platform use is not supported by this configuration.
- Help text says each driver can be built as a module; Makefile symbol wiring must continue to honor tristate module builds.

## Test/Build Signals

- Build signal: enabling `CONFIG_PINCTRL_SOPHGO_CV1800B=m` should build the common Sophgo module pieces plus `pinctrl-cv1800b.ko`.
- Compile-test signal: with `COMPILE_TEST=y`, each SoC option should be selectable outside `ARCH_SOPHGO` if OF is enabled.
- Dependency signal: selecting any CV18xx-derived SoC should enable `PINCTRL_SOPHGO_CV18XX_OPS`, while SG2042/SG2044 should enable `PINCTRL_SOPHGO_SG2042_OPS`.
- Menu signal: only per-SoC tristate entries are user-visible; the common and ops symbols should remain hidden implementation details.
