# Research: sources/linux/drivers/net/ethernet/emulex/benet/be_cmds.h

## Purpose

`be_cmds.h` defines the firmware command ABI used by the benet driver. It describes MCC WRBs, mailbox contents, command completion entries, asynchronous event payloads, subsystem/opcode values, request/response structures, command status encoding, flash image layouts, resource descriptors, RSS/link/PHY constants, and public command helper prototypes implemented in `be_cmds.c`.

The file is both the layout contract with adapter firmware and the internal API contract between command implementation, ethtool support, probe/setup code, and other driver modules.

## Important APIs/Data Structures

- MCC transport structures: `struct be_sge`, `struct be_mcc_wrb`, `struct be_mcc_compl`, `struct be_mcc_mailbox`, plus embedded/SGE count and completion flag masks.
- Status helpers: `enum mcc_base_status`, `enum mcc_addl_status`, `base_status()`, `addl_status()`, and completion status bit masks.
- Asynchronous event layouts: `struct be_async_event_link_state`, `struct be_async_event_grp5_qos_link_speed`, `struct be_async_event_grp5_cos_priority`, `struct be_async_event_grp5_pvid_state`, `struct be_async_event_qnq`, `struct be_async_event_misconfig_port`, and `struct be_async_fw_control`.
- Command header layouts: `struct be_cmd_req_hdr` and `struct be_cmd_resp_hdr`; response header info carries opcode/subsystem identity.
- Queue and interface commands: EQ/CQ/MCC/TX/RX create and destroy request/response layouts, AMAP context layouts, `enum be_if_flags`, and interface create/destroy structures.
- Stats layouts: BEx/Skyhawk hardware stats structures and Lancer physical-port stats structures used by non-embedded stats commands.
- Link/PHY/RSS/WOL/diagnostic layouts: link status, port transceiver reads, flow control, RSS config, beacon, loopback, DDR DMA, SEEPROM, PHY info, ACPI WOL, and QoS command structures.
- Flash and object layouts: UFI headers, image headers, flash component tables, section descriptors, flashrom parameter structures, Lancer object read/write/delete commands, object path constants, and chunk sizes.
- Resource/profile layouts: PCIe/NIC/port resource descriptors, descriptor type constants, privilege maps, profile get/set commands, active profile query, VF enable, interface-list query, and feature-control structures.
- Public prototypes at the end expose the command surface to the rest of the driver, including queue setup, firmware download, ethtool-support commands, SR-IOV/resource commands, dump controls, and feature setup.

## Control Flow

The header establishes a layered command model. Callers prepare a specific request structure with a common `be_cmd_req_hdr`, identify it by subsystem and opcode, and submit it as either an embedded WRB payload or as a non-embedded DMA buffer referenced by an SGE. Firmware returns a `be_cmd_resp_hdr` and status either through a mailbox completion or an MCC completion entry.

Asynchronous flow is modeled by reinterpreting an MCC completion as one of the event structures when the async flag is set. Event code and event type fields in completion flags select link-state, Group 5, QnQ/debug, SLIPORT, and firmware-control payload formats.

Queue creation flow is represented by command-specific request structures containing AMAP bitfield contexts plus page-address arrays. The implementation fills those contexts and DMA page arrays before firmware returns queue IDs.

Feature-specific flows use dedicated request/response structures. For example, RSS config carries table and hash key arrays; WOL uses ACPI magic-packet config structures; flash download uses UFI section metadata and flashrom/object write commands; SR-IOV uses profile resource descriptors rather than simple scalar command parameters.

## Dependencies

- Linux kernel fixed-width and endian types are assumed: `u8`, `u16`, `u32`, `u64`, `__le16`, `__le32`, `__packed`, `BIT()`, and Ethernet constants such as `ETH_ALEN`.
- Driver-local types from `be.h` are referenced in prototypes: `struct be_adapter`, `struct be_queue_info`, `struct be_eq_obj`, `struct be_tx_obj`, `struct be_dma_mem`, `struct be_resources`, `struct be_port_resources`, `struct be_vf_cfg`, and firmware/network constants.
- Hardware-register constants in `be_hw.h` complement this file: command structures refer to queue IDs and hardware behavior while `be_hw.h` defines doorbells and packet descriptors.
- The AMAP bitfield convention depends on macros elsewhere that calculate bit offsets from pseudo-structures containing one byte per hardware bit.

## Integration Points

- `be_cmds.c` includes this header to build and decode every firmware command.
- `be_ethtool.c` includes it for command prototypes and constants used by link, WOL, dump, EEPROM, RSS, self-test, and firmware-flash ethtool operations.
- Other benet driver files use the public prototypes to create queues, configure interfaces, query capabilities, manage VFs, handle link state, and push filter/RSS/VLAN changes.
- Firmware ABI integration is direct: structure packing, field order, command versions, and opcode values must match the adapter firmware for BE2/BE3/Skyhawk/Lancer variants.
- RoCE integration depends on public MCC command access through the command implementation and shared request-header semantics.

## Risks

- Structure layout changes are high risk because most structures are firmware ABI records, often packed and endian-specific.
- Some command structures have chip-version-dependent fields and command versions; using the wrong version can produce `ILLEGAL_REQUEST`, `INVALID_LENGTH`, or silent misconfiguration.
- AMAP pseudo-structures are not normal C bitfields. They only encode offsets for macros; editing them without understanding that convention can corrupt hardware context programming.
- Numerous constants encode firmware object paths, flash offsets, operation types, and image types. Incorrect values can affect firmware update and dump retrieval behavior.
- Status helper macros treat non-positive status specially; callers that pass Linux errno values or already-normalized statuses must understand the encoding.
- Public prototypes expose many domain/VF-aware functions. Passing an incorrect domain, interface ID, PF number, or VF number can configure the wrong function.

## Test/Build Signals

- Kernel build is the first validation signal: structure names, prototype signatures, and constants must match all users in the benet driver.
- ABI correctness is mainly tested by hardware command success: queue creation, link queries, stats reads, RSS updates, WOL config, EEPROM/module reads, firmware flashing, and SR-IOV profile commands.
- Warnings or failures from firmware completion statuses are strong signals of mismatched opcode, subsystem, command version, length, privilege, or field layout.
- Static checks are useful for packed layout and endian annotations, but the listed files do not contain compile-time size assertions for the firmware ABI.
- No standalone test harness is present in this header; validation depends on driver build plus runtime command coverage.
