# Research: sources/linux/drivers/edac/zynqmp_edac.c

## Purpose
This platform driver provides EDAC device support for the Xilinx/AMD ZynqMP On-Chip Memory ECC block. It reports correctable and uncorrectable OCM ECC events, records fault address/data, and optionally exposes debugfs fault injection controls.

## Important APIs and Data Structures
`struct ecc_error_info` stores an address and 64-bit fault data split into low/high words. `struct ecc_status` counts pending CE/UE events and holds the latest CE/UE info. `struct edac_priv` stores the mapped OCM register base, EDAC message buffer, cumulative counters, and debugfs injection state under `CONFIG_EDAC_DEBUG`.

The driver uses `edac_device_alloc_ctl_info()`, `edac_device_add_device()`, `edac_device_handle_ce()`, `edac_device_handle_ue()`, `devm_platform_get_and_ioremap_resource()`, `devm_request_irq()`, and EDAC debugfs helpers.

## Control Flow
`edac_probe()` maps the OCM registers, checks that ECC is enabled through `ECC_CTRL_OFST`, allocates an EDAC device, requests the platform IRQ, enables CE/UE interrupts, creates debugfs controls when enabled, and registers the EDAC device. `intr_handler()` reads `OCM_ISR_OFST`, filters CE/UE bits, gathers error info with `get_error_info()`, updates cumulative counts, and calls `handle_error()`.

Debugfs write handlers program fault-injection data registers. CE injection writes a single bit position into FID0/FID1; UE injection parses two comma-separated bit positions, rejects duplicates, writes the combined 64-bit fault mask, and writes the optional injection countdown.

## Dependencies
The source depends on EDAC core, platform devices, OF matching, interrupt APIs, MMIO register access, and `edac_module.h`. Runtime binding requires an OF node compatible with `xlnx,zynqmp-ocmc-1.0`, a memory resource, and an IRQ.

## Integration Points
The driver registers as `zynqmp-ocm-edac` and exposes errors through EDAC device class accounting. It integrates with debugfs as `/sys/kernel/debug/edac/ocm` when EDAC debug support is compiled in.

## Risks
`get_error_info()` uses `if`/`else if`, so a status value containing both CE and UE bits handles only CE in one pass. `inject_ue_write()` uses a fixed six-byte buffer and assumes both comma-separated tokens are present. Probe refuses to bind when ECC is disabled, so platforms must enable ECC before Linux driver binding.

## Test and Build Signals
Successful build requires EDAC and OF/platform support. Runtime signals are a successful `zynqmp-ocm-edac` probe, enabled OCM ECC, EDAC device registration, IRQ delivery on CE/UE bits, and optional debugfs injection files that cause EDAC CE/UE counters to increment.
