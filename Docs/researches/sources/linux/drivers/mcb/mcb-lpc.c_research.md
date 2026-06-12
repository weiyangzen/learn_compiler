# Research: sources/linux/drivers/mcb/mcb-lpc.c

## Purpose
This file implements the LPC/non-PCI carrier driver for MEN Chameleon Bus FPGA devices. It discovers supported boards via DMI, creates a platform device with a fixed memory resource, maps the Chameleon table, and registers parsed MCB child devices.

## Important APIs/Data Structures
`struct priv` stores the allocated `mcb_bus`, memory resource, and mapped base. Static resources define Chameleon header locations for SC24 and SC31 systems. `mcb_lpc_dmi_table` binds DMI matches to those resources and uses `mcb_lpc_create_platform_device()` as a callback.

## Control Flow
Module init first calls `dmi_check_system()`, which creates a platform device for a matching board. It then registers `mcb_lpc_driver`. Probe requests and maps the MMIO resource, allocates an MCB bus, parses cells with `chameleon_parse_cells()`, optionally remaps the actual table size if smaller than `CHAM_HEADER_SIZE`, and attaches discovered devices. Remove releases the MCB bus.

## Dependencies
The file depends on platform devices, DMI, MMIO helpers, MCB core APIs, and private Chameleon constants from `mcb-internal.h`.

## Integration Points
It imports the `MCB` namespace and feeds the shared parser with an LPC physical base. It provides a carrier device parent for MCB children and sysfs bus metadata through the core.

## Risks
Board support is hard-coded to DMI product versions and fixed physical addresses. The current error message in the remap path says "PCI memory" even though this is LPC. A parse failure after bus allocation must release the bus, which this file does.

## Test/Build Signals
Build requires `CONFIG_MCB_LPC`. Runtime signals are a positive DMI match, platform device registration, successful `devm_request_mem_region()`/`devm_ioremap()`, positive Chameleon parse table size, and MCB child device attachment.
