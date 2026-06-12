# Research: sources/linux/drivers/net/ethernet/microchip/lan966x/lan966x_goto.c

## Purpose
This file implements TC flower `goto` chain enable/disable support for LAN966x VCAP lookups.

## Important APIs/Data Structures
The exported functions are `lan966x_goto_port_add` and `lan966x_goto_port_del`. They pass chain IDs, a `goto_id`, the port netdev, and the driver's `vcap_ctrl` into `vcap_enable_lookups`.

## Control Flow
Add enables VCAP lookups from one chain ID to another. It translates VCAP API errors into TC-facing extack messages for unsupported chains, duplicate enablement, or generic lookup enable failure. Delete disables lookups for the given `goto_id` and reports failures through extack.

## Dependencies
It depends on `lan966x_main.h` for driver state and `vcap_api_client.h` for the lookup enable API.

## Integration Points
The TC flower path calls this file when installing or deleting goto actions that move packets between VCAP chains. It relies on `lan966x_vcap_init` having created `lan966x->vcap_ctrl`.

## Risks
Unsupported chain topology is detected only by the VCAP API. Reusing a `goto_id` can return address-in-use and is exposed as unsupported to users. Delete passes zero chain IDs because the `goto_id` identifies the lookup to disable.

## Test/Build Signals
Runtime validation includes TC flower rules with goto actions, correct extack messages for unsupported chains, and VCAP lookup state changing as rules are added and removed.
