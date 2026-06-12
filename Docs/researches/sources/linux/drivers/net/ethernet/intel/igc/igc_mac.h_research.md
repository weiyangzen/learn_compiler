# Research: sources/linux/drivers/net/ethernet/intel/igc/igc_mac.h

## Purpose
`igc_mac.h` declares the common MAC operation functions implemented in `igc_mac.c` and defines the management mode enum used by manageability pass-through logic.

## Important APIs/Data Structures
The header declares MAC helpers for PCIe master disable, copper link checking, flow-control setup/forcing, receive address initialization and RAR programming, link setup, hardware counter clearing, NVM auto-read completion, hardware semaphore release, collision distance configuration, speed/duplex reporting, management pass-through, and multicast table updates.

It defines `enum igc_mng_mode` with modes for none, ASF, pass-through, IPMI, and host-interface-only management.

## Control Flow
There is no executable control flow in the header. It establishes callable entry points used by operation tables and other driver subsystems. The management mode values are compared against firmware status bits in `igc_enable_mng_pass_thru()`.

## Dependencies
The header includes `igc_hw.h`, `igc_phy.h`, and `igc_defines.h`. Because `igc_hw.h` also includes `igc_mac.h`, the include guards prevent recursive redefinition, but the two headers are tightly coupled.

## Integration Points
`igc_mac.c` implements these declarations. Other igc files use them during hardware initialization, ethtool link/pause configuration, diagnostics, and device-specific setup. Function pointers in `struct igc_mac_operations` often refer to these routines.

## Risks
The bidirectional include relationship with `igc_hw.h` can make type ordering fragile if declarations change. Any signature change must be reflected in `struct igc_mac_operations` and all callers. The enum values must remain aligned with `IGC_FWSM_MODE_SHIFT` comparisons in MAC manageability code.

## Test/Build Signals
Compiler errors in `igc_mac.c`, `igc_hw.h`, or callers indicate declaration drift. Runtime behavior is validated indirectly through link setup, flow-control ethtool operations, multicast filtering, management pass-through behavior, and reset/NVM flows.
