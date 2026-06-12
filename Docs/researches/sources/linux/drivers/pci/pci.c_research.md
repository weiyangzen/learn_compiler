# Research: sources/linux/drivers/pci/pci.c

## Purpose

`pci.c` is a central PCI core services file. It provides generic PCI bus/device operations used by drivers, enumeration, power management, reset handling, resource ownership, capability discovery, PCIe link reporting, ACS/ARI/AtomicOp configuration, DMA alias metadata, domain allocation, and `pci=` kernel parameter parsing.

The file is intentionally broad. It does not implement a single subsystem; instead it supplies shared primitives for the rest of the PCI stack and for PCI drivers. Most exported functions operate on `struct pci_dev`, `struct pci_bus`, `struct pci_slot`, or `struct resource`, and many are weak or architecture-mediated so platform code can override behavior.

## Important APIs/data structures

- Global policy state includes `pci_power_names[]`, `pci_pci_problems`, `pci_pm_d3hot_delay`, hotplug resource defaults, `pcie_bus_config`, `pci_cache_line_size`, `pci_early_dump`, and command-line-controlled booleans for ARI, ATS, and bridge D3 policy.
- `pci_pme_list`, `pci_pme_list_mutex`, `pci_pme_work`, and `struct pci_pme_device` implement polling fallback for PME wake events.
- Capability discovery APIs include `pci_find_capability()`, `pci_find_next_capability()`, `pci_bus_find_capability()`, `pci_find_ext_capability()`, `pci_find_next_ext_capability()`, `pci_find_ht_capability()`, `pci_find_vsec_capability()`, and `pci_find_dvsec_capability()`.
- Power management APIs include `pci_update_current_state()`, `pci_platform_power_transition()`, `pci_power_up()`, `pci_set_power_state()`, `pci_enable_wake()`, `pci_wake_from_d3()`, `pci_prepare_to_sleep()`, `pci_back_from_sleep()`, `pci_finish_runtime_suspend()`, `pci_pm_init()`, and bridge D3 helpers.
- Config save/restore APIs include `pci_save_state()`, `pci_restore_state()`, `pci_store_saved_state()`, `pci_load_saved_state()`, `pci_load_and_free_saved_state()`, `pci_allocate_cap_save_buffers()`, and `pci_free_cap_save_buffers()`.
- Device enablement and command-register APIs include `pci_enable_device()`, `pci_enable_device_mem()`, `pci_reenable_device()`, `pci_disable_device()`, `pci_set_master()`, `pci_clear_master()`, `pci_set_mwi()`, `pci_intx()`, and `pci_disable_parity()`.
- Reset method infrastructure is built around `pci_reset_fn_methods[]`, `dev->reset_methods[]`, `pci_init_reset_methods()`, `__pci_reset_function_locked()`, `pci_reset_function()`, `pci_reset_function_locked()`, `pci_try_reset_function()`, `pci_probe_reset_slot()`, `pci_probe_reset_bus()`, and `pci_reset_bus()`.
- Resource APIs include `pci_find_parent_resource()`, `pci_find_resource()`, `pci_resource_name()`, `pci_request_region()`, `pci_request_regions()`, exclusive variants, release variants, PIO mapping helpers, `pci_select_bars()`, `pci_resource_to_user()`, and resource alignment sysfs support.
- PCIe tuning/reporting APIs include `pcie_set_readrq()`, `pcie_set_mps()`, `pcie_link_speed_mbps()`, `pcie_bandwidth_available()`, `pcie_get_supported_speeds()`, `pcie_get_speed_cap()`, `pcie_get_width_cap()`, and `pcie_print_link_status()`.
- Domain allocation uses IDA state for dynamic, static, OF, and ACPI-managed domain numbers when PCI domains are enabled.

## Control flow

Early file initialization establishes global defaults and parses boot-time policy. `early_param("pci", pci_setup)` splits comma-separated `pci=` arguments and routes them to generic PCI options or architecture-specific `pcibios_setup()`. Because early parameters may point into init memory, `pci_realloc_setup_params()` later duplicates string parameters such as resource alignment and ACS controls.

Device matching for command-line parameters flows through `pci_dev_str_match()` and `pci_dev_str_match_path()`. The matcher accepts either a bus/device/function path, optionally including a domain and upstream path components, or a `pci:vendor:device[:subvendor:subdevice]` ID tuple. ACS configuration and resource alignment both reuse this parser.

Capability discovery starts by locating the standard capability list based on header type and `PCI_STATUS_CAP_LIST`, then iterates standard, extended, HyperTransport, VSEC, or DVSEC capability chains. These helpers are small but widely used by PM, reset, ARI, ACS, CXL, DSN, PCI-X, and PCIe tuning code.

ACS setup begins with `pci_acs_init()` caching ACS capability position and supported flags. `pci_enable_acs()` combines IOMMU-requested default ACS policy, device-specific quirks, `disable_acs_redir=` and `config_acs=` parameters, then writes the ACS control register. `pci_acs_enabled()` and `pci_acs_path_enabled()` provide effective ACS tests for isolation decisions, accounting for PCIe device type and multifunction status.

Power management has layered control. Platform wrappers choose ACPI or MID callbacks. `pci_update_current_state()` reads platform power state and PMCSR, treating inaccessible config space as D3cold. `pci_power_up()` moves a device to D0 and tells callers when BAR restore may be needed. `__pci_set_power_state()` bounds the target state, rejects unsupported D1/D2 or quirked D3, performs native PMCSR transitions, invokes platform transitions, and propagates D3cold state to subordinate buses when a bridge loses power. Public wrappers provide locked and unlocked forms.

Wake handling combines native PME and platform wake. `pci_pme_active()` manipulates PMCSR PME bits and optionally manages a delayed polling list for devices whose PME signaling may not interrupt reliably. System sleep and runtime suspend paths choose a target low-power state, enable wake if allowed, transition power state, and unwind wake on failure.

State save/restore records the first 64 bytes of config space plus preallocated capability-specific buffers. Save order captures PCIe, PCI-X, DPC, AER, PTM, TPH, and VC state. Restore order restores PCIe and extended feature state, clears/restores AER, restores config space with BARs before command registers, restores MSI, then reapplies ACS and IOV state.

Device enablement is reference-counted through `dev->enable_cnt`. `pci_enable_device_flags()` refreshes power state, recursively enables upstream bridges, selects BARs matching I/O or memory flags, calls host bridge and arch enable hooks, applies fixups, and clears INTx disable when appropriate. `pci_disable_device()` decrements the count and only disables bus mastering and arch resources when the last user releases the device.

Reset control is method-ordered. `pci_init_reset_methods()` probes each reset function in `pci_reset_fn_methods[]` and stores supported method indices. `__pci_reset_function_locked()` tries the ordered methods until one succeeds, stops on hard errors, and treats `-ENOTTY` as "try next." Public reset wrappers lock the device and sometimes the upstream bridge, call driver error hooks around save/disable and restore, and preserve config state. Slot and bus reset code lock entire subtrees top-down, save/disable affected devices, perform hotplug slot reset or secondary bus reset, then restore top-down so bridges are configured before children.

Link and reset wait paths handle PCIe timing rules. `pci_dev_wait()` polls config space after reset while accounting for Request Retry Status and optional failed-link retraining. `pcie_wait_for_link_status()`, `pcie_retrain_link()`, and `pci_bridge_wait_for_secondary_bus()` implement link training, link-active, D3cold, conventional reset, and secondary-bus accessibility delays.

Resource code reserves and releases BAR regions using I/O port or memory resource APIs, with exclusive variants marking regions inaccessible to userspace mappings. Resource alignment boot/sysfs parameters can disable memory decoding, mark resources unset, resize or start-align memory BARs, and force later reassignment. PIO helpers bridge firmware-described I/O ranges to logic PIO mappings when available.

The tail of the file covers platform/domain helpers: VGA decode propagation, ACPI `_PR3` detection, DMA alias masks, device presence checks, hotplug-ignore propagation, weak arch hooks, OF/ACPI PCI domain allocation, extended config availability, and final `pci=` option handling.

## Dependencies

`pci.c` depends on the PCI public API and private PCI header, generic resource management, device model locking, runtime PM, ACPI and OF firmware helpers, DMI, IOMMU reset coordination, MSI restore, hotplug slots, AER/DPC/PTM/TPH/VC/ASPM helpers, logic PIO, IDA allocation, kernel workqueues, mutexes, spinlocks, module ownership, and architecture hooks such as `pcibios_*`.

Many entry points are conditional on configuration: ACPI affects platform power, `_PR3`, bridge D3, and domain allocation; OF affects static domain allocation; PCI domains require IDA tracking; PCIe features depend on PCIe capability presence; x86 DMI data affects bridge D3 safety; and `CONFIG_HAS_IOMEM` controls BAR ioremap helpers.

## Integration points

- PCI drivers call exported enable, disable, resource request, power, wake, reset, MPS/MRRS, MSI-safe restore, and capability helpers.
- Enumeration and setup paths call PM initialization, EA parsing, ACS/ARI setup, capability save-buffer allocation, resource alignment reassignment, and domain allocation.
- Sysfs code in `pci-sysfs.c` calls many of these services, including reset support, reset method initialization, runtime config PM guards, resource-to-user translation, D3cold policy update, BAR resize side effects, and bridge reset.
- Platform code integrates through weak hooks (`pcibios_enable_device()`, `pcibios_disable_device()`, `pcibios_set_master()`, `pcibios_reset_secondary_bus()`, `pci_resource_to_user()`, `pci_ext_cfg_avail()`, and others) and through ACPI/MID wrappers.
- IOMMU and isolation users depend on DMA alias metadata, ACS effective checks, and AtomicOp routing validation.
- Hotplug and error recovery use the slot, bus, bridge, and function reset paths plus driver `reset_prepare()`/`reset_done()` callbacks.
- Kernel command-line and sysfs policy surfaces feed into global PCI behavior through `pci_setup()` and the `resource_alignment` bus attribute.

## Risks

- Power transitions and reset paths are timing-sensitive and hardware-sensitive. Incorrect delay handling, config access while in D3cold, or reset without full state restoration can leave devices inaccessible.
- Reset methods intentionally cascade across mechanisms. A method returning an error other than `-ENOTTY` prevents later methods from running, so reset method ordering and probe behavior are critical.
- Tree-wide slot and bus resets must lock, save, disable, reset, and restore devices in the right order. Mistakes can race driver remove/probe, runtime PM, config access, or hotplug events.
- Resource alignment and reassignment mutate resource descriptors and disable memory decoding based on user-provided matching strings; malformed or overly broad parameters can cause disruptive reassignment.
- ACS command-line overrides can weaken or alter DMA isolation. The parser validates bitmasks but trusts administrator intent.
- PME polling allocates list entries and runs delayed work; incorrect enable/disable sequencing could leak entries or miss wake events.
- Weak architecture hooks mean behavior varies by platform, so generic assumptions about power, I/O mapping, VGA decode, or domain numbering may not hold everywhere.
- Several helpers interact with devices that may be physically removed; code relies on disconnected-device checks and config-read error detection to avoid treating absent devices as responsive.

## Test/build signals

- Build coverage should include broad PCI configurations: PCIe, ACPI, OF, PCI domains, IOMMU, hotplug, AER, DPC, ASPM, SR-IOV, and configurations where optional features are disabled.
- Unit-style or static checks should focus on refcount balance in `pci_enable_device()`/`pci_disable_device()`, lock/unlock symmetry in function/slot/bus reset paths, save-buffer allocation/free paths, and command-line parser behavior for valid and invalid match strings.
- Runtime smoke tests should verify capability discovery, device enable/disable cycles, BAR request/release cycles, PME wake enable/disable, runtime suspend/resume, D3cold bridge propagation, function reset, slot/bus reset where hardware supports it, and sysfs-triggered reset/resource operations.
- Hardware validation should include devices with slow reset readiness, PCIe links above and below 5 GT/s, devices with RRS visibility, bridges with and without link active reporting, multifunction endpoints, VFs, CXL ports with SBR masking, and systems affected by bridge D3 DMI policy.
- Boot parameter tests should cover `pci=nomsi`, `noats`, `noari`, `resource_alignment=`, hotplug sizing parameters, `pcie_bus_*`, `disable_acs_redir=`, and `config_acs=`, then confirm resulting global state or config-space changes.
