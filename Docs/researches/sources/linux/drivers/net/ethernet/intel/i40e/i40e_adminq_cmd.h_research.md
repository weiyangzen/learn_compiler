# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_adminq_cmd.h

## Purpose

`i40e_adminq_cmd.h` is the firmware/software contract for Intel i40e Admin Queue commands. It defines firmware API version constants, Admin Queue opcodes, descriptor overlay structures, indirect buffer layouts, command flags, completion fields, and compile-time size assertions for command ABI stability. The file is intentionally declarative: it does not execute commands, but every AdminQ wrapper in the driver depends on these exact layouts matching the device firmware interface.

## Important APIs and Data Structures

- Firmware version helpers include `I40E_FW_API_VERSION_MAJOR`, X722/X710 minor versions, and `I40E_FW_MINOR_VERSION(_h)`, which selects the expected minor version from `hw->mac.type`.
- `enum i40e_admin_queue_opc` assigns numeric command opcodes for AdminQ families: core AQ commands, resources, switch/VSI/VEB operations, DCB, Tx scheduler, PHY, NVM, virtualization, alternate structure, LLDP, tunnels/RSS, events, OEM, and debug commands.
- `I40E_CHECK_STRUCT_LEN` and `I40E_CHECK_CMD_LENGTH` enforce command and buffer layout sizes at compile time. Direct command structures that overlay descriptor raw parameters are expected to be 16 bytes.
- Core command structures include `i40e_aqc_get_version`, `i40e_aqc_queue_shutdown`, `i40e_aqc_mac_address_read`, `i40e_aqc_mac_address_write`, `i40e_aqc_clear_pxe`, and `i40e_aqc_switch_seid`.
- Switch and VSI structures include `i40e_aqc_get_switch_config_resp`, `i40e_aqc_add_get_update_vsi`, `i40e_aqc_add_get_update_vsi_completion`, and the 128-byte `i40e_aqc_vsi_properties_data`.
- Filter-related layouts include MAC/VLAN element buffers, promiscuous mode commands, control packet filters, and cloud filter element formats including big-buffer cloud filters.
- Link and PHY layouts include PHY ability/config structures, link status, interrupt mask, loopback, PHY debug, and PHY register access command formats.
- NVM, LLDP/DCB, tunnel/RSS, Tx scheduler, DDP, alternate RAM, and debug command structures provide the typed payloads consumed by `i40e_common.c`.

## Control Flow

The header participates in control flow through command construction rather than direct execution. Callers choose an opcode, initialize a `libie_aq_desc`, cast descriptor parameters with `libie_aq_raw`, populate the matching `struct i40e_aqc_*`, set buffer flags and lengths when an indirect payload is used, and submit the command through AdminQ send helpers. Completion paths reinterpret the same descriptor memory as response structures, so field placement and endian annotations define the runtime behavior.

The dominant pattern is direct 16-byte command overlays for small commands and indirect buffers for larger payloads such as VSI properties, switch config reports, MAC/VLAN lists, LLDP MIBs, RSS keys/LUTs, DDP sections, and debug dumps. The struct length checks are part of the control discipline: changes that would alter firmware ABI fail at build time.

## Dependencies

- Includes `<linux/net/intel/libie/adminq.h>` for base AdminQ descriptors and shared libie command types.
- Includes kernel bit and type headers for `BIT`, integer types, and endian types.
- Depends conceptually on `struct i40e_hw` and `I40E_MAC_XL710` through `I40E_FW_MINOR_VERSION(_h)`, although those are not defined here.
- Exposes constants and layouts consumed by `i40e_common.c`, `i40e_client.c` indirectly, and other i40e driver files that build AdminQ commands.

## Integration Points

- `i40e_common.c` maps most wrappers directly to opcodes and structures from this header, such as RSS, MAC address, PHY, link, VSI, switch, NVM, LLDP, tunnel, scheduler, DDP, RX-control, and cloud-filter commands.
- Client support uses VSI queue option bits such as `I40E_AQ_VSI_QUE_OPT_TCP_ENA` and invalid queue-set constants when updating client-visible VSI context.
- Firmware capability checks in common code depend on version constants and feature bit definitions in this header to decide whether to use newer command fields.
- The AdminQ descriptor ABI uses little-endian fields, so integration with callers requires `cpu_to_le*`, `le*_to_cpu`, and `FIELD_PREP`/`FIELD_GET` discipline.

## Risks

- Any size, field order, or endian change can silently break firmware communication if it bypasses the compile-time length checks or affects indirect buffers without assertions.
- Several definitions encode firmware-version-specific behavior; using fields before the negotiated API version supports them can create firmware errors or ignored settings.
- Many command/response structures share descriptor storage, so wrappers must initialize descriptors before interpreting `libie_aq_raw` fields and must avoid reading response fields after failed commands unless explicitly documented.
- Flexible or array-like response structures such as switch configuration and cloud filters require caller-provided buffer sizing; incorrect counts can underfill, overrun, or truncate command payloads.

## Test and Build Signals

- The strongest local build signal is successful compilation of all `I40E_CHECK_CMD_LENGTH` and `I40E_CHECK_STRUCT_LEN` assertions.
- Runtime signals are AdminQ return codes from wrappers using these definitions, especially invalid-parameter, unsupported-command, and buffer-size errors.
- Link, NVM, LLDP, RSS, VSI, and DDP behavior indirectly validate these layouts because they depend on firmware accepting and returning correctly interpreted descriptors.
- Static analysis should focus on command buffer sizes, endian conversions, and descriptor flag combinations rather than algorithmic behavior in this header.
