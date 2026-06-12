# Research: sources/linux/drivers/soc/hisilicon/kunpeng_hccs.c

## Purpose
This file implements the Kunpeng HCCS driver. It communicates with firmware over ACPI PCC to discover HCCS chip/die/port topology, exposes health and port attributes through sysfs, and provides lane decrease/increase controls for supported HCCS port types.

## Important APIs and Data Structures
The driver is a platform driver matching ACPI IDs `HISI04B1` and `HISI04B2`. It uses `struct hccs_dev` as the root state, topology structs from `kunpeng_hccs.h`, PCC mailbox client state, and version-specific callback tables. Sysfs kobject types are defined for ports, dies, and chips, with attributes for type, lane mode, enable, current lane count, link FSM, lane mask, CRC counts, all-linked status, linked-full-lane status, used types, and lane power-management controls.

## Control Flow
Probe rejects non-ACPI systems, allocates root state, gets version data from the ACPI match, reads the PCC channel id from `_CRS`, registers the PCC channel, queries device capabilities, queries chip/die/port topology, builds type-name mappings, and creates the sysfs topology. PCC command flow fills the correct shared-memory header for the version, rings the mailbox doorbell, waits by polling or IRQ completion, copies the response, and checks firmware return status. Sysfs reads serialize PCC queries with `hdev->lock`; lane decrease first verifies all ports of the type are idle, while lane increase checks whether ports are already full lane and then runs prepare, adapt polling, and retraining commands.

## Dependencies
The driver depends on ACPI, PCC mailbox support, platform devices, sysfs/kobject APIs, completion and mutex primitives, polling helpers, and firmware ABI definitions in `kunpeng_hccs.h`.

## Integration Points
Firmware is reached through ACPI Platform Communications Channel shared memory. User space integrates through the device's sysfs tree, organized as `chipX/dieY/hccsZ` plus misc attributes on the device kobject. ACPI match data selects either legacy polling PCC or extended PCC with TX-done IRQ.

## Risks
The firmware ABI is strict: shared memory must be 64 bytes, command completion mode must match PCCT IRQ capabilities, and response `data_len` must fit caller buffers. Topology creation manually manages kobject lifetimes and must unwind correctly. Sysfs store operations can trigger platform-wide lane changes, so validation of type names, idle status, and full-lane status is critical. Multi-BD response iteration depends on `next_id` increasing.

## Test and Build Signals
Build with `CONFIG_KUNPENG_HCCS`. Runtime signals include successful ACPI/PCC channel registration, nonzero chip count, populated sysfs chip/die/port directories, stable attribute reads, correct rejection of unsupported lane-control types, and successful cleanup on remove. Negative tests should cover PCC timeout, malformed firmware data length, missing `_CRS`, and mismatched PCCT IRQ mode.
