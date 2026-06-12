# Research: sources/linux/drivers/usb/host/ehci-platform.c

## Purpose
`ehci-platform.c` is the generic non-PCI EHCI platform driver. It supplies default power management for clock/reset-backed controllers, parses OF/ACPI/platform data quirks, configures DMA masks and endian flags, and adds a Renesas R-Car polling recovery path for stuck companion-controller handoff states.

## Important APIs/Data Structures
- `struct ehci_platform_priv` stores up to four clocks, a reset-control array, reset-on-resume flag, R-Car polling state, `timer_list`, and delayed work.
- `ehci_platform_reset()` applies pdata pre-setup hooks, capability offset, `ehci_setup()`, optional I/O watchdog disable, and Broadcom FIFO threshold tuning.
- `ehci_platform_power_on()`/`ehci_platform_power_off()` implement default clock sequencing.
- `quirk_poll_check_port_status()`, `quirk_poll_timer()`, and `quirk_poll_work()` detect an R-Car Gen3 stuck full/low-speed disconnect state and rebind the OHCI companion.
- `ehci_platform_probe()` is the generic resource, OF, reset, clock, DMA, power, and `usb_add_hcd()` setup path.

## Control Flow
Probe selects platform data or defaults, derives 64-bit DMA policy from pdata or OF match data, configures coherent DMA, gets IRQ, creates the HCD, stores pdata, parses OF flags for endian descriptors/registers, spurious overcurrent, reset-on-resume, root-hub TT, Aspeed quirks, R-Car polling, and clocks, acquires resets, deasserts reset, validates build-time endian support, powers on, maps MMIO, sets TPL support, and adds the HCD. Remove stops optional polling, removes the HCD, powers off, asserts reset, drops clocks, releases the HCD, and clears default platform data. Suspend stops polling, suspends EHCI, powers down, asserts reset, and unwinds on reset failure. Resume deasserts reset, powers on, waits for companion devices, resumes EHCI with optional reset, refreshes runtime PM state, and restarts polling.

## Dependencies
The driver depends on platform device resources, OF/ACPI matching, common clocks, reset controls, DMA mask helpers, `usb_ehci_pdata`, OF USB helpers, timer/delayed work APIs, SoC device matching, and generic EHCI/HCD functions.

## Integration Points
Compatible strings include `"via,vt8500-ehci"`, `"wm,prizm-ehci"`, `"generic-ehci"`, `"cavium,octeon-6335-ehci"`, and `"aspeed,ast2700-ehci"`; ACPI matches `"PNP0D20"`. Platform data may override power callbacks, capability offsets, DMA mask, endianness, TT, reset-on-resume, spurious overcurrent, pre-setup, and watchdog behavior. The R-Car quirk integrates with `usb_of_get_companion_dev()` and device driver rebinding.

## Risks
This driver intentionally covers many platforms, so property interpretation is broad and can be hazardous if a device tree advertises wrong endianness, TT support, clock count, reset behavior, or capability offset. Build-time endian options are enforced at runtime to avoid silent register/descriptor corruption. The R-Car polling workaround periodically touches PORTSC and can rebind companion drivers; false positives are mitigated by a second check and delay but still affect runtime behavior.

## Test/Build Signals
Build signals include platform bus, OF or ACPI, reset controller, clock framework, USB HCD, and EHCI core. Runtime signals include successful DMA mask setup, no endian configuration errors, correct clock/reset unwind on probe failure, root hub enumeration, suspend/resume on reset-on-resume platforms, Broadcom FIFO threshold programming for `"brcm,xgs-iproc-ehci"`, and R-Car Gen3 recovery without repeated `"failed"` rebind logs.
