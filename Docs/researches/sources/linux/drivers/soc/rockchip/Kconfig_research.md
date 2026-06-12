# Research: sources/linux/drivers/soc/rockchip/Kconfig

## Purpose
Defines Rockchip SoC driver configuration switches for GRF defaults, IO voltage domains, and DTPM hierarchy support.

## Important APIs/Data Structures
- The file is guarded by `ARCH_ROCKCHIP || COMPILE_TEST`.
- `ROCKCHIP_GRF` is a bool defaulting on for Rockchip architectures.
- `ROCKCHIP_IODOMAIN` is a tristate depending on OF.
- `ROCKCHIP_DTPM` is a tristate depending on DTPM and module builds.

## Control Flow
Kconfig resolves user/default selections into build symbols. There is no runtime code.

## Dependencies
Depends on architecture or compile-test coverage, OF for IO-domain, and DTPM for the thermal power hierarchy.

## Integration Points
Symbols in this file directly control objects listed in the Rockchip Makefile: `grf.o`, `io-domain.o`, and `dtpm.o`.

## Risks
The `ROCKCHIP_DTPM` dependency on `DTPM && m` restricts it to module-capable builds; unexpected built-in expectations will not be met. Missing OF dependency on GRF is implicit in the driver's OF use but not encoded here.

## Test/Build Signals
Validate with Rockchip defconfigs and `COMPILE_TEST`. Expected output is the selected Rockchip SoC driver objects and no unmet dependency warnings.
