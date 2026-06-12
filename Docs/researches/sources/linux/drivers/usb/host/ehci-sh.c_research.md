# Research: sources/linux/drivers/usb/host/ehci-sh.c

## Purpose
`ehci-sh.c` is the SuperH EHCI host-controller platform glue driver. It defines a direct EHCI `hc_driver`, maps platform resources, handles optional interface/function clocks, and registers/removes the HCD for `"sh_ehci"` platform devices.

## Important APIs/Data Structures
- `struct ehci_sh_priv` stores optional interface and function clocks plus the created HCD.
- `ehci_sh_reset()` sets `ehci->caps = hcd->regs` and delegates to `ehci_setup()`.
- `ehci_sh_hc_driver` maps standard EHCI callbacks directly.
- `ehci_hcd_sh_probe()` creates the HCD, maps MMIO, allocates private platform storage, gets optional `"usb_fck"` and `"usb_ick"` clocks, enables them, adds the HCD, and stores drvdata.
- `ehci_hcd_sh_remove()` and `ehci_hcd_sh_shutdown()` handle teardown and shutdown callback dispatch.

## Control Flow
Probe rejects disabled USB, gets IRQ, creates the HCD, maps resource 0, allocates `ehci_sh_priv`, gets optional clocks, enables function then interface clocks, calls `usb_add_hcd()`, enables wakeup, and stores the private wrapper as platform drvdata. Error paths disable any enabled clocks and release the HCD. Remove removes and releases the HCD, then disables clocks. Shutdown calls the HCD driver's shutdown callback if present.

## Dependencies
The file depends on platform resources, optional common clock framework handles, USB HCD core, and EHCI core callbacks supplied by the wider EHCI driver compilation unit.

## Integration Points
The driver registers as platform alias `"sh_ehci"` and uses direct `hc_driver` callbacks instead of `ehci_init_driver()`. The EHCI capability base is assumed to be the mapped resource base. Platform drvdata is not the HCD itself but `struct ehci_sh_priv`, so remove/shutdown retrieve the HCD through `priv->hcd`.

## Risks
Clocks are optional and ignored if missing, so boards requiring clocks must expose them correctly for probe to work. The code uses `clk_enable()` without `clk_prepare()`, matching older clock patterns but requiring providers that tolerate it. The failure label name `fail_request_resource` handles both mapping and allocation failures. Because drvdata points to wrapper private data, generic platform HCD shutdown helpers cannot be used directly.

## Test/Build Signals
Build signals include SuperH platform support, clock framework, and EHCI core. Runtime signals include successful probe with or without optional clocks, root hub enumeration, correct clock disable on remove or failed `usb_add_hcd()`, and shutdown dispatch through the HCD driver.
