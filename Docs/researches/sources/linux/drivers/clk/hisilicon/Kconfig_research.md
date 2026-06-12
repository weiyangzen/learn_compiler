# Research: sources/linux/drivers/clk/hisilicon/Kconfig

## Purpose
This Kconfig file defines the configuration surface for HiSilicon clock and reset drivers, including the specific options relevant to `hi3519`, `hi3559a`, `hi3660`, and the `hi3660` stub clock provider.

## Important APIs/Data Structures
- Visible symbols include `COMMON_CLK_HI3519`, `COMMON_CLK_HI3559A`, `COMMON_CLK_HI3660`, and `STUB_CLK_HI3660`.
- Shared reset support is controlled by `RESET_HISI`, which selects `RESET_CONTROLLER`.

## Control Flow
- Architecture-native or `COMPILE_TEST` builds can enable the individual clock drivers.
- `COMMON_CLK_HI3519` and `COMMON_CLK_HI3559A` select `RESET_HISI`; `COMMON_CLK_HI3660` does not, while `STUB_CLK_HI3660` additionally depends on `MAILBOX`.
- `default ARCH_HISI` or `default COMMON_CLK_HI3660` makes the symbols auto-enable on relevant configurations.

## Dependencies
- Depends on `ARCH_HISI`, `COMPILE_TEST`, `MAILBOX`, and the Hisilicon Makefile.

## Integration Points
- Directly controls whether the source files in this work item enter the build.
- Encodes the split between full clock-controller drivers and mailbox-backed stub clocks.

## Risks
- The asymmetry between bool and tristate options can surprise maintainers when changing link behavior.
- Reset-driver selection is implicit for some SoCs, so Kconfig edits can unintentionally break probe-time reset setup.

## Test/Build Signals
- `COMPILE_TEST` provides good cross-architecture build coverage.
- Symbol defaults and dependencies are the primary build-time validation mechanism for the associated source files.
