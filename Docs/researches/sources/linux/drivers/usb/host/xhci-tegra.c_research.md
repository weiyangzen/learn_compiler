# Research: sources/linux/drivers/usb/host/xhci-tegra.c

## Purpose
This file is the NVIDIA Tegra platform glue driver for xHCI/XUSB host controllers. It binds Tegra-specific MMIO regions, clocks, resets, regulators, PHYs, power domains, firmware loading, mailbox communication, OTG role handling, wake events, and suspend/resume behavior to the generic xHCI host-controller driver.

## Important APIs/Data Structures
- `struct tegra_xusb` is the per-controller state. It stores device and HCD pointers, MMIO bases, IRQs, SoC data, clocks, resets, power-domain devices, regulators, padctl handle, PHY arrays, USB PHY notifier state, firmware DMA allocation, saved context, wake IRQs, and suspend flags.
- `struct tegra_xusb_soc` describes a SoC variant: firmware name, supplies, PHY layout, port offsets/counts, context-save register lists, mailbox register layout, SoC operation callbacks, wake count, and feature flags such as `has_ipfs`, `has_bar2`, `lpm_support`, and `otg_reset_sspi`.
- `struct tegra_xusb_soc_ops` abstracts mailbox and CSB register access so older SoCs can use FPCI windows while Tegra234 uses BAR2.
- `struct tegra_xusb_fw_header` mirrors the 256-byte XUSB firmware header and drives ROM firmware loading.
- Mailbox objects include `enum tegra_xusb_mbox_cmd` and `struct tegra_xusb_mbox_msg`; helpers pack/unpack command/data fields and decide whether ACK/NAK is required.
- Main driver entry points are `tegra_xusb_probe()`, `tegra_xusb_remove()`, `tegra_xusb_shutdown()`, PM callbacks, `tegra_xhci_setup()`, and `tegra_xhci_hub_control()`.

## Control Flow
Probe allocates and initializes `struct tegra_xusb`, chooses SoC data from the OF match table, maps controller/FPCI/IPFS or BAR2 resources, gets xHCI and mailbox IRQs, configures optional wake IRQs, acquires padctl and padctl IRQ, then obtains clocks, resets or generic power domains, regulators, and PHYs. It creates the primary HCD, enables clocks/regulators/PHYs, sets a 40-bit coherent DMA mask for Falcon firmware access, optionally requests firmware, ungates partitions, configures BARs/FPCI/IPFS, loads firmware, adds the USB2 HCD, creates/adds the shared USB3 HCD, requests mailbox and padctl IRQs, enables firmware messages, initializes optional USB PHY OTG notifiers, enables wakeup on roothubs, and enables runtime PM when padctl IRQ support exists.

Firmware setup has two paths. SoCs with an external firmware name request the blob, copy it into coherent DMA memory, program Falcon/CSB load registers from the firmware header, start Falcon, and wait for `STS_CNR` to clear. SoCs without a firmware name use the already-loaded IFR firmware path, wait for Falcon readiness, and read the firmware timestamp through a BAR2 firmware-header ioctl.

Mailbox interrupt handling is split into a hard IRQ and thread. The hard IRQ clears mailbox interrupt bits and reports firmware hangs, then wakes the thread. The thread ignores messages while runtime/system suspended, unpacks firmware output, releases mailbox ownership for no-ACK commands, and dispatches commands. The handler acknowledges clock-rate requests, optionally rescales SuperSpeed clocks, saves USB3 DFE/CTLE context through padctl, toggles HSIC idle state, enables/disables LFPS detection, and sends ACK/NAK responses when needed.

Power management enters ELPG by disabling event interrupts, verifying active ports are suspended, recording UTMI pad state, suspending xHCI, saving IPFS/FPCI context registers, optionally enabling padctl sleepwalk/wake, powergating partitions, powering off PHYs, and disabling clocks. Exit reverses that sequence: enable clocks, ungate partitions, handle wake status, reinitialize or power PHYs, reprogram UTMI pad power after LP0, reconfigure controller BAR/IPFS state, restore context, reload firmware, re-enable mailbox messages, disable sleepwalk, resume xHCI, and restore event interrupts.

The xHCI override hooks add Tegra behavior to generic xHCI. `tegra_xhci_quirks()` enables `XHCI_LPM_SUPPORT` for capable SoCs. `tegra_xhci_hub_control()` powers UTMI pads around USB2 resume/reset/suspend/connect-clear/test operations and delegates the actual hub request to `xhci_hub_control()`.

## Dependencies
- Linux platform-driver, OF, IRQ, firmware, DMA, clock, regulator, reset, PM runtime/domain, PHY, USB PHY/OTG/role, and Tegra PMC/padctl APIs.
- Generic xHCI internals from `xhci.h`, including HCD setup, hub control, port status reads, xHCI suspend/resume/shutdown, roothub state, command/status registers, and quirk flags.
- Tegra XUSB padctl APIs for HSIC idle, USB3 context save, LFPS detection, sleepwalk/wake, remote-wake detection, USB3 companion lookup, and UTMI pad power control.
- Device-tree compatible strings select the static SoC tables for Tegra124, Tegra210, Tegra186, Tegra194, and Tegra234.

## Integration Points
- Registers as platform driver `tegra-xusb` and matches `nvidia,tegra124-xusb`, `nvidia,tegra210-xusb`, `nvidia,tegra186-xusb`, `nvidia,tegra194-xusb`, and `nvidia,tegra234-xusb`.
- Initializes `tegra_xhci_hc_driver` through `xhci_init_driver()` with Tegra reset and hub-control overrides, then uses it for primary and shared HCD creation.
- Integrates with firmware files declared by `MODULE_FIRMWARE()` for Tegra124, Tegra210, Tegra186, and Tegra194.
- Coordinates with padctl and USB PHY OTG notification to switch host/none roles, control companion USB3 port power, and optionally reset SSPI on OTG host entry.
- Provides wake integration through padctl IRQ, optional platform wake IRQs, roothub wakeup, and PM sleep/runtime callbacks.

## Risks
- Probe has many ordered resources. Error paths must unwind HCDs, firmware DMA memory, powergates, PHYs, regulators, clocks, power domains, and padctl references in the correct order.
- Firmware loading relies on a fixed 256-byte header layout, little-endian fields, a 40-bit Falcon DMA limit, and hardware polling timeouts; malformed firmware or inaccessible DMA memory can prevent controller startup.
- Mailbox ownership and ACK/NAK sequencing are timing-sensitive. Sending normal messages while firmware owns the mailbox returns busy or timeout.
- ELPG entry requires all enabled ports to be suspended; active ports abort runtime/system suspend with `-EBUSY`.
- USB2 pad power is manipulated around generic hub operations. Incorrect port indexes or OTG/HNP exceptions can cause disconnects, resume failures, or excessive power use.
- SoC tables encode register offsets, port counts, PHY ordering, and feature flags. A wrong table entry can break only one hardware generation while leaving others unaffected.

## Test/Build Signals
- Build signals include successful compilation with Tegra, xHCI, PM, firmware, PHY, padctl, regulator, clock, reset, and power-domain dependencies enabled.
- Device-tree binding/runtime signals include successful resource mapping, clock/regulator/PHY acquisition, firmware timestamp log, USB2 and USB3 HCD registration, mailbox IRQ registration, and roothub wakeup initialization.
- Firmware/mailbox tests should observe `MBOX_CMD_MSG_ENABLED` success, ACK/NAK handling for clock and padctl commands, and firmware-hang diagnostics if `MBOX_SMI_INTR_FW_HANG` is raised.
- PM validation should exercise runtime suspend/resume, system suspend/resume with wake enabled and disabled, remote wake, and failure when ports are not in U3.
- OTG validation should exercise ID notifications, host-mode entry/exit, UTMI pad power changes, USB3 companion port power, and optional SSPI reset behavior.
