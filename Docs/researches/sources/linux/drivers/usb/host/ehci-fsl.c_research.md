# Research: sources/linux/drivers/usb/host/ehci-fsl.c

## Purpose
This file is the Freescale/NXP SoC EHCI host-controller driver. It adapts ARC/Freescale USB controller variants to the generic EHCI core, handling platform data, host/OTG mode selection, PHY mode programming, endian flags, snooping registers, hardware errata, and SoC-specific power management.

## Important APIs and Data Structures
- `fsl_ehci_hc_driver` is initialized from the generic EHCI `hc_driver` with `ehci_fsl_overrides`.
- `ehci_fsl_overrides` adds `struct ehci_fsl_priv` storage and replaces reset/setup with `ehci_fsl_setup()`.
- `struct fsl_usb2_platform_data` is the central platform contract for operating mode, PHY mode, controller version, endian flags, errata flags, port enables, power budget, init/exit hooks, and PM save fields.
- `ehci_fsl_setup_phy()` selects ULPI, serial, UTMI, UTMI-wide, UTMI-dual, or no-PHY mode and validates PHY clock status.
- `ehci_fsl_usb_setup()` programs cache snooping, priority/age/stream-control registers, errata flags, and per-port PHY setup.
- PM helpers cover generic Freescale suspend/resume, deep-sleep restore, and special MPC512x register save/restore.

## Control Flow
- Probe requires platform data and verifies a host-capable operating mode before getting IRQ and creating an HCD with the parent device as sysdev.
- It maps registers, stores them into platform data, applies power budget, calls optional platform `init()`, enables wrapper control bits for specific controller versions and errata, and calls `usb_add_hcd()`.
- OTG mode optionally gets a USB2 PHY, registers this HCD as OTG host, and marks PHY initialization as skipped by the generic HCD.
- `ehci_fsl_setup()` runs during HCD reset: it applies endian flags, points `ehci->caps` at offset `0x100`, marks root-hub TT support, calls `ehci_setup()`, applies MPC512x SBUS tuning, and reinitializes Freescale wrapper state.
- Remove detaches OTG host state if present, removes the HCD, calls optional platform `exit()`, and releases the HCD.
- PM suspend either delegates to MPC512x handling, prepares ports for controller suspend, or saves wrapper PHY control state for deep sleep; resume reverses this and may reset/reinitialize the controller.

## Dependencies
- Includes generic EHCI headers plus `ehci-fsl.h` for wrapper register offsets and masks.
- Depends on `linux/fsl_devices.h` for platform data and Freescale-specific constants, and on OF helpers for compatibility checks.
- Optional OTG behavior depends on `CONFIG_USB_OTG`, `usb_get_phy()`, and `otg_set_host()`.
- PM behavior depends on `CONFIG_PM`, `CONFIG_PPC_MPC512x`, Freescale deep-sleep helpers, and platform data save fields.

## Integration Points
- Built by `CONFIG_USB_EHCI_FSL`; the Makefile also builds `fsl-mph-dr-of.o` for related platform/OF setup.
- The generic EHCI core provides scheduling, IRQ, hub, and URB operations after this driver sets controller-specific reset behavior.
- `ehci-fsl.h` constants are used for wrapper registers before and after the standard EHCI register region.
- OTG integration allows a dual-role controller configured as `FSL_USB2_DR_OTG` to register this HCD as the host side.
- Root hub behavior is influenced by flags set here, such as `has_fsl_hs_errata`, `has_fsl_susp_errata`, `has_fsl_port_bug`, `need_oc_pp_cycle`, and integrated TT support.

## Risks
- The driver depends heavily on accurate platform data; missing or wrong operating mode, controller version, endian flags, or PHY mode can prevent enumeration or corrupt register accesses.
- Freescale wrapper registers are big-endian and include write-one-to-clear bits; read-modify-write sequences must preserve `CONTROL_REGISTER_W1C_MASK` behavior.
- PHY clock validation differs by controller version and errata; overly broad checks can reject valid hardware, while missing checks can hang the controller.
- Deep-sleep resume resets and reinitializes hardware, so root hub lost-power signaling must stay aligned with USB core expectations.
- OTG probe error paths after `usb_add_hcd()` must avoid leaking PHY references or leaving an OTG host pointer installed.
- MPC512x PM manually saves/restores EHCI registers and changes root-hub state; it is sensitive to command/status ordering.

## Test and Build Signals
- Compile coverage comes from `CONFIG_USB_EHCI_FSL`, with additional paths for `CONFIG_USB_OTG`, `CONFIG_PM`, and `CONFIG_PPC_MPC512x`.
- Probe tests should cover DR host, MPH host, and DR OTG platform modes.
- PHY-mode tests should exercise ULPI, serial, UTMI, UTMI-wide, UTMI-dual, and no-PHY configurations with representative controller versions.
- Suspend/resume tests should include ordinary suspend, Freescale deep sleep, MPC512x suspend, and OTG host mode.
- Runtime failure signals include "No platform data", "Non Host Mode", "USB PHY clock invalid", DMA/USB transfer errors under load, and devices failing to re-enumerate after resume.
