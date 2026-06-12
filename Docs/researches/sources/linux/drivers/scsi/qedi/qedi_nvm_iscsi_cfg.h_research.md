# Research: sources/linux/drivers/scsi/qedi/qedi_nvm_iscsi_cfg.h

## Purpose

`qedi_nvm_iscsi_cfg.h` defines the packed firmware/NVM iSCSI configuration layout consumed by qedi boot information code. It models the iSCSI configuration image as fixed-size PF-specific blocks containing generic flags, initiator network and CHAP settings, and up to four boot targets per PF.

## Important APIs and Data Structures

- `NUM_OF_ISCSI_TARGET_PER_PF` and `NUM_OF_ISCSI_PF_SUPPORTED` define four boot targets per PF and four supported PF blocks.
- Address/name unions provide both word and byte views for DHCP vendor IDs, IPv4 addresses, IPv6 addresses, iSCSI names, CHAP names, CHAP passwords, and LUN fields.
- `struct nvm_iscsi_initiator_ipv4` and `struct nvm_iscsi_initiator_ipv6` store static/DHCP network parameters, DNS, iSNS/SLP/RADIUS addresses, and IPv6 subnet prefix config.
- `struct nvm_iscsi_generic` stores global control flags such as CHAP, DHCP TCP/IP, DHCP iSCSI, IPv6, IPv4 fallback, iSNS login modes, address redirect, and mutual CHAP.
- `struct nvm_iscsi_initiator` combines IPv4/IPv6 network data, initiator IQN, CHAP credentials, VLAN/IP version fields, and initiator control flags.
- `struct nvm_iscsi_target` stores target enable/login status flags, TCP port, IP version, IPv4/IPv6 target address, LUN, target IQN, and target CHAP credentials.
- `struct nvm_iscsi_block` wraps a PF-mapped block ID, generic settings, one initiator, and the target array.
- `struct nvm_iscsi_cfg` is the full image header plus PF block array and includes version/signature masks.

## Control Flow

This header has no executable control flow. `qedi_main.c` fetches an NVM iSCSI image into a DMA buffer, selects the block whose ID maps to the device absolute PF, checks block flags, and then reads initiator/target fields through the structures defined here to populate iSCSI boot sysfs objects.

## Dependencies

- Requires kernel bit macro support for `BIT()`, supplied by the broader kernel include environment.
- The structures assume firmware-defined field sizes and offsets. Comments document offsets within the 6 KiB NVM block and the total image layout.
- `qedi_main.c` depends on these definitions for masks, offsets, flags, and typed access to the NVM image.

## Integration Points

- `qedi_get_nvram_block()` uses `NVM_ISCSI_CFG_BLK_*` masks and PF mapping flags to select the active PF block.
- Boot ethernet sysfs code reads generic DHCP/IPv6 flags, initiator IP fields, VLAN fields, and MAC data.
- Boot initiator sysfs code reads `initiator_name`.
- Boot target sysfs code reads target enable flags, target IQN, IP address, port, LUN, and CHAP/mutual CHAP fields.
- The QED common NVM API fills a `qedi_nvm_iscsi_image` buffer whose internal iSCSI config shape must match these structures.

## Risks

- Layout drift between firmware and this header would silently corrupt boot sysfs interpretation because the code reads fixed offsets and fixed-size fields.
- The structure definitions are not explicitly annotated with packing in this file, so correctness depends on natural C layout matching the documented firmware layout.
- Some field names contain spelling mistakes such as `primay_radius_server`; external code must preserve names or update all users.
- CHAP secret fields are defined as fixed-length byte arrays and are exposed by boot sysfs code; callers must respect enable flags and fixed lengths.
- Endianness is not transformed in the header; readers must know whether fields arrive in host order or firmware order.

## Test and Build Signals

- Build validation is primarily compile-time use by `qedi_main.c` boot sysfs code.
- Runtime validation requires hardware or mocked NVM images with IPv4, IPv6, DHCP, VLAN, primary/secondary targets, CHAP, and mutual CHAP combinations.
- Static checks should compare `sizeof(struct nvm_iscsi_block)` and field offsets against the documented 0x1800-byte block contract and firmware specifications.
