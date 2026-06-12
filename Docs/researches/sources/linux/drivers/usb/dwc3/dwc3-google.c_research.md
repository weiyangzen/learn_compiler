# Research: sources/linux/drivers/usb/dwc3/dwc3-google.c

## Purpose
`dwc3-google.c` is a Google-specific flattened DWC3 glue driver. It manages Google USB configuration syscon registers, resets, clocks, power domains, USB2-only mode, PME wake interrupts, host hibernation entry/exit, and direct DWC3 core probing.

## Important APIs/Data Structures
`struct dwc3_google` embeds `struct dwc3` and stores bulk clocks, four reset controls, the non-sticky reset, two attached power domains (`psw` and `top`), device links, a genpd notifier, USB configuration regmap and offsets, high-speed and SuperSpeed PME IRQs, and state flags for USB2-only and hibernation. Register definitions cover host PMU state, PME interrupt mask/enable/clear/status, and USB2-only mode.

## Control Flow
Probe attaches power domains and device links, registers a notifier on the `psw` domain, gets the USB configuration syscon and two offsets, programs USB2-only mode if no `usb3-phy` appears in `phy-names`, enables all clocks, obtains four named resets, deasserts them, requests disabled PME IRQs, gets the memory resource, enables device wakeup, and calls `dwc3_core_probe()` with clocks/resets ignored.

The PM-domain notifier handles hibernation transitions: when `psw` powers off it requests PMU D3 and asserts non-sticky reset; when it powers on it clears PME IRQs, deasserts non-sticky reset, and requests D0. PME IRQ handling clears interrupt status and resumes the xHCI child only when in hibernation and host role. System and runtime suspend call common DWC3 suspend first, then wrapper suspend. Host role with wakeup or autosuspend enters hibernation by keeping `top` active, enabling PME IRQ wake, and setting `is_hibernation`; otherwise it asserts resets and disables clocks. Resume exits hibernation or restores USB2-only/clocks/resets, then calls common DWC3 resume.

## Dependencies
The driver depends on platform, clocks, reset bulk APIs, regmap/syscon, generic PM domains and notifiers, device links, IRQ APIs, PM runtime, and local `core.h`/`glue.h`. It calls common DWC3 core and PM exports directly.

## Integration Points
This is a flattened driver embedding `struct dwc3`, so `dwc3_core_probe()` sets platform driver data for common remove/PM lookup. Power-domain integration is central: the `top` domain is held for hibernation wake while `psw` can power off. The DWC3 xHCI child is resumed from PME IRQs. USB2-only mode is inferred from missing USB3 PHY firmware and programmed in wrapper registers before core operation.

## Risks
Hibernation depends on several moving parts: PM-domain notifier order, PME IRQ enable/wake state, top-domain runtime reference, non-sticky reset, and PMU state polling. Any imbalance can leave wake disabled or a domain pinned on. `dwc3_google_pm_domain_deinit()` must undo links and notifiers on probe failure and remove. Wrapper suspend skips work if the device is already runtime suspended, so state transitions must match PM core expectations. USB2-only programming must be repeated after non-hibernation resume because wrapper context may be lost.

## Test/Build Signals
Build with Google compatible `"google,lga-dwc3"`, PM domains, regmap/syscon, reset, clocks, IRQ, runtime PM, and DWC3 host support. Runtime signals include successful attachment to `psw` and `top` domains, PME IRQs requested with `IRQ_NOAUTOEN`, D0/D3 PMU polling success, host hibernation wake resuming xHCI, USB2-only mode on missing USB3 PHY, and clean remove with resets asserted and PM-domain links detached.
