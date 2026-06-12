# Research: sources/linux/drivers/usb/host/ehci-brcm.c

## Purpose
This file is the Broadcom STB EHCI platform driver. It wraps the generic EHCI core with Broadcom-specific reset programming, clock handling, and a root-hub resume workaround that aligns resume completion to the start of an EHCI microframe.

## Important APIs and Data Structures
- `struct brcm_priv` stores the optional controller clock in EHCI private data.
- `ehci_brcm_hc_driver` is copied from the generic EHCI `hc_driver` and modified during init/probe.
- `brcm_overrides` supplies `.reset = ehci_brcm_reset` and extra private storage.
- `ehci_brcm_hub_control()` intercepts `GetPortStatus` to align clearing `PORT_RESUME` to SOF timing.
- `ehci_brcm_reset()` sets big-endian MMIO, maps EHCI caps/regs, resets the controller, writes Broadcom instruction registers, and then calls `ehci_setup()`.

## Control Flow
- Module init initializes the EHCI driver table with Broadcom overrides and registers the platform driver.
- Probe sets a 32-bit DMA mask, gets IRQ, replaces the hub-control method with `ehci_brcm_hub_control()`, creates the HCD, enables an optional clock, maps registers, and calls `usb_add_hcd()`.
- The custom reset path runs during generic HCD startup and applies Broadcom bus-underflow and reboot-lockup workarounds.
- Remove removes the HCD, disables the clock, and releases the HCD.
- Suspend calls `ehci_suspend()` with device wakeup intent and disables the clock; resume re-enables the clock, reapplies Broadcom instruction-register tuning, calls `ehci_resume()`, and resets runtime-PM state.

## Dependencies
- Depends on Linux clock, DMA, I/O polling, platform device, USB HCD, and EHCI core headers.
- Device-tree matching covers `brcm,ehci-brcm-v2` and `brcm,bcm7445-ehci`.
- Uses `readl_relaxed_poll_timeout_atomic()` and `local_irq_save()` in the hub workaround.

## Integration Points
- Built when `CONFIG_USB_EHCI_BRCMSTB` is selected, commonly through `CONFIG_USB_BRCMSTB`.
- Integrates with the generic USB HCD core through `usb_create_hcd()` and `usb_add_hcd()`.
- Overrides EHCI hub control behavior while delegating all other root-hub requests to `ehci_hub_control()`.
- Uses `usb_hcd_platform_shutdown` for platform shutdown cleanup.

## Risks
- The probe path mutates the global copied `ehci_brcm_hc_driver.hub_control`; ordering is safe during probe but any future multi-variant override must avoid races.
- SOF alignment disables local interrupts briefly; extending that section would increase latency risk.
- Big-endian MMIO is forced, so using this driver on incompatible hardware would misread registers.
- Broadcom instruction-register constants are hardware workaround values and need strong regression coverage before changing.
- Resume must reapply the instruction-register tuning because hardware may lose state during clock gating.

## Test and Build Signals
- Compile coverage comes from `CONFIG_USB_EHCI_BRCMSTB`.
- Runtime probe should report an EHCI bus for matching Broadcom STB DT nodes and enable async suspend.
- Resume tests should exercise suspended ports near resume completion and verify absence of babble/reset regressions.
- Clock-provider tests should cover both optional-clock-present and optional-clock-absent configurations.
