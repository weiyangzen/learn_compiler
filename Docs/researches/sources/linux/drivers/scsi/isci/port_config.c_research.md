# Research: sources/linux/drivers/scsi/isci/port_config.c

## Purpose

`port_config.c` implements the ISCI port configuration agent. It validates hardware-supported phy-to-port layouts and handles link-up/link-down events differently for manual port configuration (MPC) and automatic port configuration (APC).

## Important APIs/Data Structures

- Public functions are `sci_port_configuration_agent_construct`, `is_port_config_apc`, and `sci_port_configuration_agent_initialize`.
- `enum SCIC_SDS_APC_ACTIVITY` describes APC decisions: skip a phy, add a phy, or start a timer to wait for more link-up information.
- The file uses `struct sci_port_configuration_agent` fields such as `phy_configured_mask`, `phy_ready_mask`, `phy_valid_port_range`, `link_up_handler`, `link_down_handler`, `timer`, and `timer_pending`.
- Helper functions compare SAS addresses, find an existing matching port by local and attached SAS addresses, validate port range legality, and validate MPC/APC phy layouts.

## Control Flow

- Construction clears ready/configured masks, nulls handlers, clears timer state, and resets all valid port ranges.
- Initialization reads `ihost->oem_parameters.controller.mode_type`. Manual mode validates explicit OEM phy masks, assigns phys to matching ports during validation, installs MPC link handlers, and initializes the MPC timer. Automatic mode validates contiguous SAS-address groups, installs APC handlers, and initializes the APC timer.
- MPC validation ensures assigned phys are not duplicated, each manual port starts at its own index, all phys in a port share the same SAS address, and final ranges match SCU hardware rules.
- APC validation derives valid port ranges from runs of matching SAS addresses, then applies the same hardware legality checks.
- MPC link-up marks the phy ready, passes the event to `sci_port_link_up`, and records the phy as configured if the port activates it. MPC link-down clears masks, may arm a short reconfiguration timer, and calls `sci_port_link_down`.
- APC link-up with no known port records the phy as ready and starts a wait timer. Timer expiry calls `sci_apc_agent_configure_ports`, which chooses add/skip/wait based on valid ranges, existing active masks, matching ports, and whether the timer has already expired. APC link-down removes configured phys from ports.

## Dependencies

- Includes `host.h`, which supplies `struct isci_host`, the port-agent type, OEM parameters, phys, ports, locks, timers, and controller readiness helpers.
- Depends on `port.h` behavior through calls to `sci_port_get_sas_address`, `sci_port_get_attached_sas_address`, `sci_port_add_phy`, `sci_port_remove_phy`, `sci_port_link_up`, `sci_port_link_down`, and `sci_port_is_valid_phy_assignment`.
- Depends on phy address helpers and the common `SCI_MAX_PHYS`/`SCI_MAX_PORTS` dimensions.
- Uses kernel timers and spinlocks to serialize deferred configuration under `ihost->scic_lock`.

## Integration Points

- This file is the policy layer between OEM/user configuration (`probe_roms.h` data loaded into the host) and runtime port operations in `port.c`.
- `port.c` enforces per-port validity and performs the actual hardware/libsas transitions after this file decides which port and phy should be paired.
- `probe_roms.h` defines `SCIC_PORT_MANUAL_CONFIGURATION_MODE` and `SCIC_PORT_AUTOMATIC_CONFIGURATION_MODE`, which select this file's initialization path.
- APC timer expiry may transition the controller to ready after configuring all pending ready phys.

## Risks

- Hardware port-layout constraints are encoded as mask/range rules. Mistakes can permit unsupported layouts such as illegal phy 1/2 grouping or identical SAS addresses across incompatible ports.
- MPC validation mutates ports by adding phys while validating; partial failure paths depend on higher-level initialization to handle any prior side effects.
- APC intentionally waits for possible wider ports. Timer choice affects whether a phy is attached to a narrow port too early or discovery is delayed.
- Link handlers are function pointers installed at initialization; uninitialized or mismatched mode handlers would break all link event processing.
- Masks use low four bits for phys. Any future hardware with more phys would require broad changes.

## Test/Build Signals

- Build signals include successful compilation with `host.h`, `port.h`, and `probe_roms.h` mode definitions in agreement.
- Runtime debug/behavioral signals include correct controller-ready transition after APC timer expiry and correct phy masks after link-up/link-down.
- Validation should cover manual x1, x2, x4, invalid duplicated masks, invalid starting indexes, APC wide-port formation, APC timer fallback to narrow ports, and link-down reconfiguration.
- No standalone tests are present; effective testing requires simulated or real phy link events and OEM parameter combinations.
