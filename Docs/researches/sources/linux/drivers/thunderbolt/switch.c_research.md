# Research: sources/linux/drivers/thunderbolt/switch.c

## Purpose

`switch.c` is the main Thunderbolt/USB4 router and port utility implementation. It handles switch allocation/configuration/add/remove, port initialization and adapter enablement, topology traversal, link width and lane bonding, NVM sysfs integration, authorization sysfs policy, suspend/resume, wake programming, DisplayPort resource management, switch lookup, and selected hardware-specific bridge/xHCI operations.

## Important APIs and Data Structures

- Switch lifecycle: `tb_switch_alloc()`, `tb_switch_alloc_safe_mode()`, `tb_switch_configure()`, `tb_switch_add()`, `tb_switch_remove()`, `tb_switch_reset()`, `tb_switch_resume()`, `tb_switch_suspend()`, and `tb_sw_set_unplugged()`.
- Port utilities: `tb_port_state()`, `tb_wait_for_port()`, `tb_port_unlock()`, `tb_port_enable()`, `tb_port_disable()`, HopID allocation/release helpers, `tb_next_port_on_path()`, link speed/generation/width helpers, lane bonding helpers, adapter enable helpers for USB3/PCIe/DP, and DP HPD/hop helpers.
- NVM support: `tb_switch_nvm_read()` and internal NVM validation/authentication/sysfs helpers.
- Switch lookup: `tb_switch_find_by_link_depth()`, `tb_switch_find_by_uuid()`, `tb_switch_find_by_route()`, and `tb_switch_find_port()`.
- Device model objects: `tb_switch_type`, sysfs attribute groups, runtime PM ops, release callback, and uevent callback.
- Internal auth cache: `struct nvm_auth_status` list keyed by switch UUID.

## Control Flow

Switch allocation reads upstream port and base switch config through the control channel, determines generation, prepares route/depth/enabled fields, allocates port objects and HopID IDAs, records VSE capability offsets, initializes the Linux device, and marks the root switch authorized. Safe-mode allocation builds a reduced switch object for firmware recovery.

`tb_switch_configure()` writes router configuration to hardware. USB4 routers get CM version and plug-event delay programming, then `usb4_switch_setup()`. Legacy routers require plug-event capability and write the enabled/depth/route fields. Both paths enable plug events afterward.

`tb_switch_add()` first sets up DMA/NVM access, initializes NVM metadata, reads DROM for identity, sets UUID, initializes each port, applies quirks, links default dual-lane ports, updates link attributes, initializes CLx/TMU, enables USB4 port hotplug, adds the Linux device, adds USB4 port children, registers NVMem devices, enables wake/runtime PM, and initializes debugfs. Removal recursively removes downstream switches and XDomain devices, removes retimers, disables plug events when still reachable, removes NVM and USB4 ports, then unregisters the device.

Port flow centers on config-space reads and writes. `tb_init_port()` reads port config, finds PHY/USB4/adapter capabilities, derives control credits and total credits, and initializes port metadata. Adapter enable functions program USB3, PCIe, and DP adapter control registers. Path code uses HopID allocation and topology traversal helpers from this file.

Link management updates current speed/width from lane adapter registers, initializes bonded flags, enables/disables lane bonding across both ends of a dual-link connection, supports USB4 Gen 4 asymmetric widths, updates credits after width changes, and emits userspace change events when link attributes change.

NVM sysfs flow stages writes through `tb_nvm_write_buf()`. Authentication validates and writes the staged image if necessary, then authenticates through USB4 NVM operations or DMA port flash flows. Host-router DMA authentication may disconnect paths and keep the PCI root port awake; device-router authentication polls status and power-cycles the switch.

Suspend recursively suspends downstream switches, disables plug events, programs wake flags, and sets sleep through USB4 or link-controller helpers. Resume verifies device identity by UID, reconfigures the switch, reports wakes for system resume, disables wakes, reinitializes TMU, resumes downstream ports, unlocks ports, and marks lost devices unplugged.

## Dependencies

- Linux delay, hex, IDR/IDA, module, NVMem provider, PM runtime, restartable syscall, sizes, slab, and string helpers.
- `tb.h` for core Thunderbolt types, config-space operations, logging, DROM, LC, TMU, CLx, USB4, DMA port, tunnel/domain, retimer, XDomain, and debugfs helpers.
- `path.c` via `tb_path_deactivate_hop()` for reset cleanup.
- `nvm.c` for generic NVM allocation, version, validation, staging, and NVMem registration.
- `quirks.c` via `tb_check_quirks()`.

## Integration Points

- NHI/domain code creates root and downstream switches and calls these lifecycle functions.
- Tunnel/path code depends on initialized ports, HopID allocators, link metadata, adapter enablement, DP resource allocation, and link-width management.
- USB4 helper modules provide router/port-specific operations for setup, NVM, wake, asym links, hotplug, and child USB4 port devices.
- Sysfs exposes authorization, key, identity, link attributes, NVM authentication/version, and selected quirk-dependent controls to userspace.
- Retimers are removed from switch ports during switch teardown.

## Risks

- Switch add/remove is multi-stage and partially device-model visible; failures after `device_add()` must unwind USB4 ports and device registration correctly.
- Recursive removal and suspend/resume must handle mixed downstream switches, XDomain devices, retimers, and unplugged hardware.
- Authorization sysfs mutates topology and emits uevents under the domain lock; race handling depends on `mutex_trylock()` and restartable syscalls.
- Link bonding/asymmetric width changes coordinate both ends of a link and can fail due to timeout, unplug, unsupported generation, or locked ports.
- NVM authentication can intentionally make devices disappear or require power cycling; status caching by UUID must outlive device instances but not leak on normal unplug.
- Safe-mode switches lack most capabilities, so attribute visibility and NVM paths must avoid assuming full port/config data.

## Test and Build Signals

- Build validates broad Thunderbolt core integration: DROM, LC, TMU, CLx, USB4, DMA port, NVM, retimer, and bus/device model symbols.
- Runtime hotplug should create switch devices with correct identity, link attributes, sysfs attributes, USB4 port children, and retimers.
- Authorization tests should cover approve, disapprove, challenge, key set/clear, recursive child disapproval, and uevent values.
- Link tests should cover single, dual, Gen 4 dual, asymmetric TX/RX, unplug during width change, and credit updates.
- PM tests should cover runtime and system suspend/resume with downstream devices, wake flags, lost-device detection, and UID mismatch.
- NVM tests should cover safe mode, USB4 NVM, DMA-port NVM, host router authentication, device router authentication, auth-on-disconnect, and failure status reporting.
