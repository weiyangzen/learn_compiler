# Research: sources/linux/drivers/usb/host/ehci-fsl.h

## Purpose
This header centralizes Freescale/NXP SoC USB non-EHCI register offsets and bit definitions used by the Freescale EHCI platform driver. It describes controller-specific system interface, PHY, snooping, priority, and control registers that sit around the standard EHCI register block.

## Important APIs and Data Structures
- The file exports preprocessor constants only; it defines no functions or structures.
- Register offsets include `FSL_SOC_USB_SBUSCFG`, `FSL_SOC_USB_PORTSC1`, `FSL_SOC_USB_USBMODE`, `FSL_SOC_USB_CTRL`, `FSL_SOC_USB_SNOOP1`, and related system-interface registers.
- PHY and port-mode masks include `PORT_PTS_MSK`, `PORT_PTS_UTMI`, `PORT_PTS_ULPI`, `PORT_PTS_SERIAL`, and `PORT_PTS_PTW`.
- Control bits include `USBMODE_CM_HOST`, `USBMODE_ES`, `USB_CTRL_USB_EN`, `UTMI_PHY_EN`, `ULPI_PHY_CLK_SEL`, and `PHY_CLK_VALID`.
- Erratum and timing helpers include `CONTROL_REGISTER_W1C_MASK`, `SNOOP_SIZE_2GB`, and `UTMI_PHY_CLK_VALID_CHK_RETRY`.

## Control Flow
- There is no runtime control flow in this header.
- The constants are consumed by `ehci-fsl.c` probe, setup, PHY selection, suspend, and resume paths.
- Several definitions encode write-one-to-clear concerns, which influence read-modify-write ordering in the C file.

## Dependencies
- Protected by `_EHCI_FSL_H` include guards.
- Assumes the including file has Linux integer types and I/O helper context available.
- Closely depends on `ehci-fsl.c` and Freescale platform data definitions from `linux/fsl_devices.h`.

## Integration Points
- `ehci-fsl.c` uses these offsets against `hcd->regs`, whose base points to the Freescale USB controller register region rather than only the EHCI operational block.
- The standard EHCI code is reached after Freescale-specific setup uses these definitions to put the controller in host mode, select PHY mode, enable snooping, and apply errata flags.
- Device-tree/platform data settings determine which constants become active at runtime.

## Risks
- Many registers are explicitly big-endian in comments; using little-endian accessors would corrupt controller state.
- `CONTROL_REGISTER_W1C_MASK` must be cleared during read-modify-write sequences to avoid accidentally acknowledging status bits.
- The register layout varies by controller version; using a constant on unsupported hardware can cause invalid PHY setup.
- Bit names overlap conceptually with generic EHCI `PORTSC` fields, so maintainers must distinguish Freescale wrapper registers from standard EHCI registers.

## Test and Build Signals
- Compile coverage comes from `CONFIG_USB_EHCI_FSL`.
- Build failures usually indicate missing constants used by `ehci-fsl.c` or include-order problems.
- Runtime validation includes successful host-mode setup on ULPI, UTMI, UTMI-wide, serial, and no-PHY configurations.
- Regression signals include PHY clock-valid failures, inability to enumerate devices after resume, and snooping-related DMA data corruption.
