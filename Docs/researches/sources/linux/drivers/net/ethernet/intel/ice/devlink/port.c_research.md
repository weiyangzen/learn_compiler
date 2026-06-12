# Research: sources/linux/drivers/net/ethernet/intel/ice/devlink/port.c

## Purpose
This file implements devlink port support for physical functions, virtual functions, and dynamically added PCI subfunction ports. It also implements port split/unsplit requests through firmware port options and manages activation, deletion, MAC address, and state controls for dynamic ports.

## Important APIs/Data Structures
- `ice_active_port_option` caches the active firmware port option index for diagnostic printing.
- Firmware port option structures from AdminQ define split count (`pmd`), active/pending option indices, and per-lane speeds.
- PF, VF, and SF devlink port operations tables implement split/unsplit, VF MAC get/set, SF delete, SF MAC get/set, and SF state get/set.
- `struct ice_dynamic_port` from `port.h` stores SF-related devlink port state, MAC, VSI, representor ID, subfunction number, and activation/attachment flags.

## Control Flow
- PF port creation builds physical devlink attributes, optionally queries split options for PF 0, sets switch ID from PCI DSN, then registers the port with split operations.
- Port split reads firmware options, searches for the next option matching the requested split count, writes the selected option, activates NVM write state, and reports that a reboot is required.
- VF port creation builds PCI VF attributes, sets switch ID, and registers with MAC get/set operations. Destroy removes any rate leaf first, then unregisters the port.
- SF creation starts with `ice_devlink_port_new()`, which validates requested attributes, requires switchdev eswitch mode, reserves an SF number, allocates an `ice_dynamic_port` and VSI, inserts it into PF xarrays, and attaches it to eswitch.
- SF devlink operations can set/get MAC only while detached, activate/deactivate via `ice_sf_eth_activate()` and `ice_sf_eth_deactivate()`, report admin/op state, and delete the dynamic port.
- Dynamic port deallocation deactivates the port, erases xarray reservations, detaches eswitch, frees VSI, and frees memory.

## Dependencies
This file depends on `ice.h`, `devlink.h`, `port.h`, `ice_lib.h`, `ice_fltr.h`, eswitch helpers, and subfunction Ethernet helpers. It uses AdminQ port option APIs, NVM semaphore/write activation APIs, devlink port registration APIs, xarray allocation, PCI dynamic MSI-X capability checks, and Ethernet address helpers.

## Integration Points
PF and VF lifecycle code call create/destroy helpers declared by `devlink.h` and `port.h`. Dynamic SF ports integrate with PF `dyn_ports` and `sf_nums` xarrays, the eswitch attach/detach path, VSI allocation/free, SF auxiliary device port creation, and devlink-rate leaf cleanup.

## Risks
- Port split is device-wide firmware state but exposed on PF 0 only; requests require reboot/EMP activation semantics and can be confusing if pending options exist.
- Split selection cycles among firmware options with the same split count, so repeated identical requests may change lane speeds or option details.
- Dynamic SF allocation has multiple rollback stages; missed erase/free would leak xarray reservations, VSIs, or eswitch attachments.
- SF MAC mutation is restricted to detached state, but callers must also ensure activation and auxiliary-device lifetimes are synchronized.
- `ice_active_port_option` is file-global, so it represents the latest queried active option rather than per-PF independent state.

## Test/Build Signals
Build signals include availability of devlink port APIs, xarray helpers, eswitch/SF functions, and AdminQ port option definitions. Runtime signals include visible PF/VF/SF devlink ports, working `devlink port split/unsplit` error messages and debug option tables, VF function MAC get/set behavior, SF port new/del in switchdev mode, SF state transitions, and clean dynamic port teardown.
