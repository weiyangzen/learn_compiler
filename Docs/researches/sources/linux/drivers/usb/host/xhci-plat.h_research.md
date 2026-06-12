# Research: sources/linux/drivers/usb/host/xhci-plat.h

## Purpose

`xhci-plat.h` defines the extension contract used by generic and SoC-specific platform xHCI drivers.

## Important APIs/Data Structures

- `struct xhci_plat_priv` contains optional firmware name, quirk bitmask, power-lost flag, sideband suspend marker, and lifecycle callbacks for start/init/suspend/resume/post-resume.
- `hcd_to_xhci_priv()` and `xhci_to_priv()` recover private platform data from the generic `xhci_hcd`.
- `xhci_plat_probe()` lets wrapper drivers reuse generic platform HCD setup.
- `xhci_plat_remove()` and `xhci_plat_pm_ops` let wrapper drivers share removal and PM behavior.

## Control Flow

The header defines callback slots rather than implementing logic. `xhci-plat.c` invokes these callbacks around generic setup/start/suspend/resume. SoC wrappers populate constant `xhci_plat_priv` instances and pass them to `xhci_plat_probe()`.

## Dependencies

The header forward-declares `struct device`, `struct platform_device`, and `struct usb_hcd`. Its macros require `hcd_to_xhci()` to be visible where used, which is satisfied by source files including `xhci.h`.

## Integration Points

Renesas R-Car/RZ and Marvell/Broadcom platform support use this structure to inject firmware loading, register initialization, reset behavior, and quirk bits without duplicating generic platform xHCI probe code.

## Risks

The private data is stored in `xhci->priv`; callbacks must only use fields initialized by the matching platform data. Incorrect quirk bits affect generic xHCI behavior globally for the controller. The `power_lost` and sideband flags are mutable PM state, so wrappers must not treat `xhci_plat_priv` as purely static after it is copied into HCD private storage.

## Test/Build Signals

Compile wrappers using `xhci_plat_probe()` and `xhci_plat_pm_ops`. Runtime signals are callback invocation at expected lifecycle points and correct preservation of copied private state through suspend/resume.
