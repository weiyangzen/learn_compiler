# Research: sources/linux/drivers/net/wwan/t7xx/t7xx_reg.h

## Purpose
This header centralizes t7xx hardware register offsets, interrupt bits, PCIe power/ATR/MSI-X constants, MHCCIF channel IDs, device-stage values, and DPMAIF register/mask definitions.

## Important APIs/data structures
It defines MHCCIF register offsets and H2D/D2H software interrupt bits, PCIe MAC registers for sleep, MSI-X, ATR, resume state, and device status, low-power ASPM bit helpers, external interrupt numbers, and `enum t7xx_int`. The DPMAIF section defines UL/DL base addresses, queue index registers, BAT/PIT setup masks, reset bits, busy/idle bits, interrupt bits, and default aggregation/hash/timeout parameters.

## Control flow
The header has no executable flow. It supplies constants used by PCIe ATR setup, MHCCIF signaling, PCI PM, modem reset/fastboot stage handling, DPMAIF queue initialization, and interrupt dispatch.

## Dependencies
It depends only on Linux bit helpers. All consumers must perform the correct address translation from device register addresses to mapped host MMIO windows.

## Integration points
`t7xx_pci.c`, `t7xx_pcie_mac.c`, `t7xx_mhccif.c`, `t7xx_modem_ops.c`, `t7xx_state_monitor.c`, and DPMAIF implementation files use these constants as their hardware ABI.

## Risks
Register constants are high-risk because errors affect hardware access globally. Duplicated `MISC_RESET_TYPE_PLDR` appears with the same value and should not change behavior, but it is a maintenance smell. Bit masks must match hardware documentation and endian expectations in descriptor code.

## Test/build signals
Build validates macro names in consumers. Runtime signals include successful PCIe register translation, correct interrupt routing, DPMAIF queue setup, suspend/resume acknowledgments, and accurate device-stage detection during boot/fastboot.
