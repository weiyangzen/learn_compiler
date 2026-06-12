# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_prototype.h

## Purpose

`i40e_prototype.h` is the shared-code declaration hub for i40e functions that are not exposed through standard function pointer tables. It gives the rest of the driver a single contract for Admin Queue commands, shared hardware setup, NVM access, PHY/register access, DDP package operations, and small inline version/link-speed helpers.

The header does not implement hardware behavior beyond inline helpers. Its main role is API stability: it establishes function signatures and type dependencies between implementation files such as NVM, Admin Queue, common hardware setup, PHY, DCB, switching, and package/profile code.

## Important APIs/Data Structures

Major API groups declared here include:

- Admin Queue lifecycle and send path: `i40e_init_adminq()`, `i40e_shutdown_adminq()`, `i40e_clean_arq_element()`, `i40e_asq_send_command()`, `i40e_asq_send_command_atomic()`, and `i40e_asq_send_command_atomic_v2()`.
- Admin Queue firmware commands: firmware version, debug register access, PHY configuration, MAC/link setup, VSI/VEB setup, MAC/VLAN filters, VF messaging, switch configuration, resource acquire/release, NVM read/write/erase, LLDP/DCB, UDP tunnels, bandwidth configuration, cloud filters, port suspend/resume, and RX control register access.
- Common hardware setup: `i40e_init_shared_code()`, `i40e_pf_reset()`, `i40e_clear_hw()`, `i40e_clear_pxe_mode()`, `i40e_get_link_status()`, `i40e_update_link_info()`, MAC/PBA helpers, and queue pre-configuration.
- NVM APIs: `i40e_init_nvm()`, `i40e_acquire_nvm()`, `i40e_release_nvm()`, `i40e_read_nvm_word()`, `i40e_read_nvm_module_data()`, `i40e_read_nvm_buffer()`, checksum helpers, and NVM update command/event helpers.
- PHY and package APIs: PHY register accessors, `i40e_get_phy_address()`, DDP write/list/flash helpers, package segment lookup, profile write, and profile rollback.
- Inline helpers: `i40e_virtchnl_link_speed()`, Admin Queue API version comparisons, and firmware version comparisons.

The declarations depend on data structures such as `struct i40e_hw`, `struct libie_aq_desc`, `struct i40e_asq_cmd_details`, `struct i40e_arq_event_info`, many `struct i40e_aqc_*` Admin Queue payload types, `struct i40e_nvm_access`, `struct net_device`, and `struct ethtool_flash`.

## Control Flow

As a header, this file has minimal runtime control flow. It uses conventional include guards and pulls in `linux/ethtool.h`, `linux/avf/virtchnl.h`, `i40e_debug.h`, and `i40e_type.h` before publishing prototypes.

The inline `i40e_virtchnl_link_speed()` maps `enum i40e_aq_link_speed` values to `enum virtchnl_link_speed` values with a switch. Unsupported or unknown speeds return `VIRTCHNL_LINK_SPEED_UNKNOWN`.

The inline version helpers compare major/minor pairs:

- `i40e_is_aq_api_ver_ge()` checks Admin Queue API greater-than-or-equal.
- `i40e_is_aq_api_ver_lt()` negates that comparison.
- `i40e_is_fw_ver_ge()` checks firmware greater-than-or-equal.
- `i40e_is_fw_ver_lt()` negates that comparison.
- `i40e_is_fw_ver_eq()` checks exact firmware major/minor equality.

Two convenience macros, `i40e_aq_set_phy_register()` and `i40e_aq_get_phy_register()`, forward to extended PHY register APIs with default MDIO parameters.

## Dependencies

This header depends on kernel ethtool types, virtchnl link-speed definitions, i40e debug masks, and the core i40e type definitions. It also references many command payload types whose layouts are defined outside this file. Because it is widely included, it is sensitive to type completeness and include ordering.

The header's declarations match implementations across several source files, including the NVM implementation in `i40e_nvm.c`. Admin Queue and firmware command declarations depend on `libie_aq_desc` and `enum libie_aq_err`, which are part of the Admin Queue interface used by this driver.

## Integration Points

Implementation files include this header to publish and consume shared-code functions. For example, `i40e_nvm.c` includes it to use Admin Queue resource/NVM helpers and to expose its own NVM APIs. Driver setup code uses common and Admin Queue prototypes to initialize hardware, configure switches/VSI resources, discover capabilities, and manage link state. VF-related code uses the virtchnl conversion helper when translating physical link status into VF-facing link speed values.

Because this file is a shared contract, changing a prototype affects all callers and implementations. Changes to inline helpers affect every translation unit that includes the header.

## Risks

- Prototype drift between this header and implementation files will cause compile-time failures or, if hidden by conditional builds, ABI-like inconsistencies inside the driver.
- The header exposes broad Admin Queue command surfaces with many pointer arguments. Callers must provide correctly sized buffers and compatible structures; the header itself cannot enforce those runtime contracts.
- The version comparison helpers only compare major/minor values. Build numbers or patch versions are ignored by design.
- `i40e_virtchnl_link_speed()` must stay aligned with both Admin Queue link speed enums and virtchnl enums. A new link speed added to one side could silently map to unknown until this helper is updated.
- As a central include, adding heavy dependencies here can increase rebuild scope or create include cycles.

## Test/Build Signals

The primary build signal is successful compilation of all implementation files that include this header. Function signature mismatches, missing structure declarations, or stale enum names will fail quickly at compile time. Sparse or compiler warnings can also catch incompatible pointer types across Admin Queue payload calls.

Runtime signals are indirect: successful device initialization, Admin Queue command execution, NVM access, PHY access, and VF link-speed reporting all rely on declarations in this header matching real implementations. There are no direct tests in this header; coverage comes from building the driver and exercising the APIs it declares.
