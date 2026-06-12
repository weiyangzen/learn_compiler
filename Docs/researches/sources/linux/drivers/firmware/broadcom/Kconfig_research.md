# Research: sources/linux/drivers/firmware/broadcom/Kconfig

## Purpose
This Kconfig file defines the build-time configuration switches for Broadcom firmware helper drivers in this directory. It covers the BCM47xx NVRAM parser, BCM47xx SPROM fallback provider, and Broadcom BNXT firmware manager that communicates with OP-TEE.

## Important APIs/Data Structures
Kconfig does not define C APIs or data structures, but it declares three symbols:
- `BCM47XX_NVRAM`: bool option for Broadcom router NVRAM parsing.
- `BCM47XX_SPROM`: bool option for deriving SPROM data from NVRAM and registering fallbacks.
- `TEE_BNXT_FW`: tristate option for the Broadcom BNXT firmware manager on the TEE bus.

## Control Flow
Configuration flow is dependency-driven. `BCM47XX_NVRAM` is available for BCM47XX, ARCH_BCM_5301X, or compile testing. `BCM47XX_SPROM` depends on `BCM47XX_NVRAM` and selects `GENERIC_NET_UTILS`, reflecting its use of network/MAC utility helpers. `TEE_BNXT_FW` depends on either an ARCH_BCM_IPROC plus OP-TEE environment or compile-test plus generic TEE support, and defaults to enabled on ARCH_BCM_IPROC.

## Dependencies
`BCM47XX_NVRAM` depends on platform families or compile-test. `BCM47XX_SPROM` depends on NVRAM and selects network utility support. `TEE_BNXT_FW` depends on OP-TEE/TEE infrastructure and Broadcom iProc or compile-test.

## Integration Points
These symbols feed `sources/linux/drivers/firmware/broadcom/Makefile`, which maps each symbol to its object file. They also constrain which exported functions from the Broadcom C files can exist in a build. The help text documents the expected firmware data sources: flash NVRAM for router configuration, SPROM data derived for ssb/bcma SoC devices, and a TEE trusted application for BNXT firmware management.

## Risks
Because `BCM47XX_SPROM` depends on `BCM47XX_NVRAM`, SPROM fallback support is unavailable without the NVRAM parser even if downstream code expects fallback SPROM data. `TEE_BNXT_FW` is tristate while the NVRAM/SPROM options are bool, so integration with consumers must handle modular availability for BNXT but built-in-only style availability for BCM47xx helpers. Compile-test combinations may build code without real hardware coverage.

## Test/Build Signals
Expected build signals are object selection through the Broadcom Makefile: `bcm47xx_nvram.o` for `CONFIG_BCM47XX_NVRAM`, `bcm47xx_sprom.o` for `CONFIG_BCM47XX_SPROM`, and `tee_bnxt_fw.o` for `CONFIG_TEE_BNXT_FW`. Configuration tests should confirm dependency enforcement and that `TEE_BNXT_FW` can be built as built-in or module.
