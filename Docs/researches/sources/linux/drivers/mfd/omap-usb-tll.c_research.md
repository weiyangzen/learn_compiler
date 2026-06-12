# Research: sources/linux/drivers/mfd/omap-usb-tll.c

## Purpose

This file drives the TI OMAP USB TLL block used by OMAP EHCI and OHCI host controllers. It discovers TLL channel count, prepares channel clocks, programs TLL channel modes for OHCI, EHCI TLL, and HSIC ports, and exports helper functions consumed by the OMAP USB host wrapper.

## Important APIs/Data Structures

- `struct usbtll_omap` contains the TLL MMIO base, channel count, and a flexible array of per-channel clocks.
- Global `tll_dev` and `tll_lock` serialize access to the single TLL device used by exported helper calls.
- `omap_tll_init()`, `omap_tll_enable()`, and `omap_tll_disable()` are exported GPL APIs declared in `omap-usb.h`.
- `ohci_omap3_fslsmode()` maps OMAP OHCI port-mode enums to the TLL `FSLSMODE` field.
- `omap_usb_mode_needs_tll()` centralizes whether a port mode requires TLL channel configuration and clocking.

## Control Flow

- `usbtll_omap_probe()` maps the TLL registers, enables runtime PM, reads `OMAP_USBTLL_REVISION`, infers two or three channels, allocates state, and prepares each channel clock if present.
- Probe stores the device in global `tll_dev` only after channel clocks are prepared; exported helper functions return `-ENODEV` before that point.
- `omap_tll_init()` resumes the TLL device, finds whether any configured port needs TLL, writes shared clock configuration, then iterates channels to program OHCI FS/LS, EHCI TLL, or HSIC channel settings and enables channels.
- `omap_tll_enable()` resumes the device and enables per-channel clocks for port modes that need TLL.
- `omap_tll_disable()` disables those channel clocks and drops the runtime PM reference.
- Removal clears `tll_dev`, unprepares and releases clocks, and disables runtime PM.

## Dependencies

- Depends on platform-device probing, MMIO accessors, clocks, spinlocks, runtime PM, OF matching, and OMAP USB platform data enums.
- The host driver in `omap-usb-host.c` includes the local header and calls all three exported APIs.
- The TLL driver must bind to `ti,usbhs-tll` and registers at `fs_initcall()` to precede the host wrapper.

## Integration Points

- `omap-usb-host.c` uses `omap_tll_init()` during probe and `omap_tll_enable()`/`omap_tll_disable()` during runtime PM.
- Port-mode semantics are shared through `usbhs_omap_platform_data`, so DT parsing in the host wrapper determines TLL register programming here.
- Channel clock names follow `usb_tll_hs_usb_ch%d_clk`, indexed from zero.
- The exported helpers use `tll_dev` rather than a passed TLL object, making this driver a singleton service for the platform.

## Risks

- `tll_dev` is global and protected only by a spinlock around pointer and register-state access; all helper users assume a single TLL instance.
- `omap_tll_init()` uses the TLL channel count while indexing `pdata->port_mode[]`; malformed platform data could mismatch expected OMAP port limits.
- Channel clock acquisition failures are tolerated, so hardware may operate with missing optional clocks only if the platform truly does not need them.
- The helper runtime PM pattern spans init/enable/disable calls; imbalance or skipped disable paths can leave the TLL clocked.
- Incorrect OHCI mode mapping changes FS/LS wiring and may fail only at USB device attach time.

## Test/Build Signals

- Build signal: exported `omap_tll_*` symbols must satisfy the host wrapper.
- Probe signal: TLL revision determines two or three channels; unknown revisions fall back to three with debug output.
- Runtime signal: host runtime resume should enable TLL channel clocks only for non-unused, non-EHCI-PHY modes.
- Hardware signal: ULPI scratch writes in `omap_tll_init()` and working OHCI/EHCI enumeration validate channel configuration.
