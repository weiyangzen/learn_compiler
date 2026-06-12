# Research: sources/linux/drivers/pci/controller/dwc/pcie-stm32.h

## Purpose
This header centralizes STM32MP25 PCIe syscfg register definitions shared by the STM32 root-complex and endpoint drivers. It avoids duplicating the controller mode and LTSSM bit definitions used by both files.

## Important APIs and Data Structures
The header defines `to_stm32_pcie(x)` as a `dev_get_drvdata((x)->dev)` helper for converting a `struct dw_pcie *` to the STM32 wrapper stored as device driver data. It also defines the `SYSCFG_PCIECR` offset and field values: `STM32MP25_PCIECR_TYPE_MASK`, `STM32MP25_PCIECR_EP`, `STM32MP25_PCIECR_RC`, and `STM32MP25_PCIECR_LTSSM_EN`.

## Control Flow
There is no executable control flow in this header. Its definitions are consumed when the RC driver selects root-complex mode and toggles LTSSM, and when the endpoint driver selects endpoint mode and responds to host PERST# by enabling or disabling LTSSM.

## Dependencies
The file includes `<linux/bits.h>` for `BIT()` and `GENMASK()` and `<linux/device.h>` for device-driver data access. It assumes the including C file has a compatible STM32 wrapper type stored as driver data.

## Integration Points
`pcie-stm32.c` and `pcie-stm32-ep.c` both include this file and use the same syscfg register contract. The values integrate with a syscon regmap looked up by compatible string `st,stm32mp25-syscfg`.

## Risks
Because `to_stm32_pcie()` is type-agnostic, it depends on both STM32 C files storing the expected wrapper at probe time. Incorrect `SYSCFG_PCIECR` bit definitions would affect both RC and EP modes, potentially enabling LTSSM with the wrong device type.

## Test and Build Signals
Build signals are simple: both STM32 drivers must compile with this header and resolve all macros. Runtime validation comes indirectly from successful mode selection, LTSSM enable/disable, and PCIe enumeration or endpoint link-up on STM32MP25 hardware.
