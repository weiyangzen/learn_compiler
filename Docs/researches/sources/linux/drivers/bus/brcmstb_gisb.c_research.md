# Research: sources/linux/drivers/bus/brcmstb_gisb.c
## Purpose
This driver manages Broadcom STB GISB arbiters. It exposes a timeout knob, decodes captured bus-error and breakpoint information, wires interrupt handlers and panic/die notifiers, and preserves the configured timeout across suspend/resume so internal SoC bus faults can be diagnosed instead of silently hanging.

## Important APIs/Data Structures
`struct brcmstb_gisb_arb_device` holds the mapped register base, the SoC-specific offset table, endianness mode, a timeout lock, master-name decoding data, and the saved timeout value for PM restore. The various `gisb_offsets_*` tables abstract layout differences between Broadcom SoCs.

Key helpers are `gisb_read()`, `gisb_write()`, `gisb_read_address()`, `gisb_read_bp_address()`, `brcmstb_gisb_arb_decode_addr()`, and `brcmstb_gisb_master_to_str()`. Entry points include the IRQ handlers, the notifier callback `dump_gisb_error()`, and `brcmstb_gisb_arb_probe()`.

## Control Flow
`brcmstb_gisb_arb_probe()` resolves IRQs, maps the register block, selects the proper offset table from the OF match data, reads optional master masks and names, registers timeout/TEA/breakpoint IRQ handlers, and links the device into a global list. The first probed arbiter also installs die/panic notifiers and, on MIPS, a bus-error fixup handler.

At runtime a timeout or target-abort interrupt lands in `brcmstb_gisb_timeout_handler()` or `brcmstb_gisb_tea_handler()`, both of which call `brcmstb_gisb_arb_decode_addr()`. That helper checks whether the capture registers are valid, reads the captured address and bus master, prints a critical diagnostic line, and clears the captured error.

Breakpoint interrupts follow a similar path in `brcmstb_gisb_bp_handler()`, while panic/die notifications walk the global device list and decode any latched GISB errors for postmortem logging. Sysfs attribute `gisb_arb_timeout` lets users read or change the arbitration timeout register under a mutex.

## Dependencies
The file depends on platform devices, OF matching, Linux notifiers, IRQ management, PM hooks, and MMIO accessors with both little- and big-endian variants. On MIPS builds it also depends on architecture-specific bus-error trap integration.

## Integration Points
The driver binds to Broadcom-compatible GISB arbiter nodes such as `"brcm,bcm7445-gisb-arb"` and related variants. It integrates with the wider kernel through sysfs, panic/die notifier chains, optional MIPS bus-error handling, and PM save/restore.

The `brcm,gisb-arb-master-mask` and `brcm,gisb-arb-master-names` DT properties let platform firmware annotate captured master IDs for better diagnostics.

## Risks
This driver is mostly diagnostic infrastructure, but it runs in failure paths where timing and observability matter. Incorrect offset tables or bad endianness would yield misleading captured addresses and masters precisely when the system is already unstable.

The global notifier/list design also means multiple arbiters share panic-time reporting. If registration order or removal semantics changed, stale list entries could compromise crash-time diagnostics.

## Test/Build Signals
Build signals are the OF match table, `module_init()`, PM ops, and optional MIPS hooks. Runtime signals include `registered irqs` logs, sysfs visibility of `gisb_arb_timeout`, and critical `GISB:` messages when timeouts, target aborts, or breakpoints occur. Suspend/resume correctness is signaled by the timeout register retaining its configured value after resume.
