# Research: sources/linux/drivers/soc/hisilicon/kunpeng_hccs.h

## Purpose
This header defines the data model and firmware message ABI for the Kunpeng HCCS driver. It describes the chip/die/port topology, PCC mailbox client state, version-specific operations, subcommands, request parameters, response formats, and shared descriptor layout.

## Important APIs and Data Structures
Key structures are `hccs_dev`, `hccs_chip_info`, `hccs_die_info`, `hccs_port_info`, `hccs_mbox_client_info`, and `hccs_verspecific_data`. Firmware ABI structures include request parameters for chip, die, port, and lane operations; `hccs_link_status`; `hccs_req_desc`; `hccs_rsp_desc`; and union `hccs_desc`. `enum hccs_subcmd_type` names the firmware subcommands, and `enum hccs_port_type` defines HCCS-v1/v2 type ids.

## Control Flow
The header has no executable control flow. It supplies the types consumed by `kunpeng_hccs.c` when probing ACPI/PCC, querying topology, creating sysfs kobjects, and issuing power-management lane operations.

## Dependencies
The header assumes Linux definitions for devices, ACPI devices, mailbox clients, completions, kobjects, mutexes, and integer types are included by the C file before use.

## Integration Points
It is private to the HCCS driver implementation and encodes the contract between the driver and platform firmware over PCC shared memory. Sysfs topology objects also embed the kobjects defined here.

## Risks
The descriptor sizes are tied to a 64-byte PCC communication area. Changing struct packing or field sizes would break firmware ABI assumptions. `HCCS_DIE_MAX_PORT_ID` is constrained to avoid multi-BD loop termination problems.

## Test and Build Signals
Compile coverage through `kunpeng_hccs.c` verifies structure visibility. Runtime firmware queries validate that request and response structures match the platform PCC implementation.
