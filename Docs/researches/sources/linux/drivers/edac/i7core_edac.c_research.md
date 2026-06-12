# Research: sources/linux/drivers/edac/i7core_edac.c

## Purpose
`i7core_edac.c` implements EDAC support for Intel Nehalem/Westmere/Lynnfield integrated memory controllers. It discovers per-socket multi-function PCI blocks, builds a channel/DIMM topology, exposes scrub-rate and error-injection controls, and correlates MCE bank 8 memory events with controller-local corrected-error counters.

## Important APIs/data structures
- `struct i7core_dev`: groups all PCI functions belonging to one memory controller socket and links them in `i7core_edac_list`.
- `struct i7core_pvt`: per-controller private state with bound MCR/channel PCI functions, DIMM/channel properties, CE counters, scrub controls, and sysfs helper devices.
- `struct i7core_info`: cached MC control/status/DOD/channel-map registers.
- `struct i7core_inject`: holds sysfs-configured error-injection parameters.
- Device tables `pci_dev_descr_*` and `pci_dev_table[]`: define the expected multi-function PCI layout for different processor families.
- Key routines:
- `i7core_get_all_devices()`: finds all required companion PCI functions and groups them by inferred socket.
- `mci_bind_devs()`: binds the discovered PCI devices into `i7core_pvt`.
- `get_dimm_config()`: reads MCR and channel DOD registers to populate EDAC DIMM geometry and mode.
- `i7core_mce_check_error()`: MCE notifier filtering bank-8 memory events for this driver.
- `i7core_rdimm_check_mc_ecc_err()` / `i7core_udimm_check_mc_ecc_err()`: accumulate corrected-error counters from RDIMM or UDIMM-specific registers.
- Sysfs/error injection helpers such as `i7core_inject_enable_store()`.

## Control flow
Initialization runs `opstate_init()`, optionally performs a legacy PCI bus fixup scan for hidden Xeon non-core buses, registers the PCI probe driver, and registers an MCE decode notifier.

The PCI probe is effectively a one-shot collector. `i7core_probe()` guards with the global `probed` counter, calls `i7core_get_all_devices()`, and walks the discovered socket list. For each `i7core_dev`, `i7core_register_mci()` allocates a two-layer EDAC controller (`CHANNEL` and `SLOT`), binds the companion PCI devices, reads DIMM configuration, optionally enables scrub-rate control, registers sysfs groups, and creates a generic PCI EDAC object.

Topology discovery comes from `get_dimm_config()`: MCR function 0 provides controller status and channel map, channel control/function 0 exposes registered-versus-unbuffered characteristics, and channel address/function 1 provides DIMM geometry. The driver infers size from row/column/bank/rank parameters and labels DIMMs by socket/channel/slot.

Runtime error handling is split. Machine checks arrive through `i7core_mce_check_error()`, which ignores non-memory events and banks other than 8, selects the controller by `socketid`, and calls `i7core_check_error()`. `i7core_mce_output_error()` decodes operation type, corrected versus fatal semantics, syndrome, channel, and DIMM from the MCE status/misc fields and emits the EDAC event. Then the driver reads controller-local corrected-error counters: RDIMM systems use function-2 `MC_COR_ECC_CNT_*` registers while UDIMM systems use test registers on function 4.

Error injection and scrub-rate control are exposed through sysfs. Injection writes address-match masks and ECC/parity controls into per-channel registers after unlocking the non-core config gate. Scrub-rate support is enabled only on families where the driver sets `enable_scrub`.

## Dependencies
- Linux PCI core and a large family-specific set of Intel PCI IDs.
- EDAC core controller registration, sysfs groups, and `edac_mc_handle_error()`.
- x86 machine-check notifier chain via `mce_register_decode_chain()`.
- DMI parsing for deriving the DRAM clock used by scrub bandwidth conversion.
- SMP/CPU topology assumptions for mapping hidden socket buses and MCE `socketid` values.

## Integration points
- Uses a generic X58/QPI-related PCI device only as an anchor; the actual controller logic spans many additional functions discovered separately.
- Integrates with the EDAC core using one `mem_ctl_info` per socket.
- Registers extra sysfs devices below the EDAC node: `inject_addrmatch`, `all_channel_counts`, and the injection attributes on the controller itself.
- Hooks the x86 MCE decode chain so memory-controller events can be handled before or alongside userspace tools like `mcelog`.

## Risks
- The driver infers socket identity from bus numbering (`socket = last_bus - bus`), which is functional but fragile if firmware enumerates buses unusually.
- Hidden-device discovery relies on optional PCI fixup scanning and hard-coded device layouts; missing or moved functions will break registration.
- Corrected-error counting differs between RDIMM and UDIMM paths and uses wraparound math on 15-bit counters, so misclassification of module type would corrupt counts.
- Error injection depends on partly undocumented register behavior, including a required write of `8` to `MC_CFG_CONTROL`.
- Probe is globally serialized with a single `probed` flag, so partial failures can affect subsequent attempts until full teardown.

## Test/build signals
- Build signals: requires x86 MCE support, PCI, DMI, and EDAC.
- Probe-time signals: logs detected family, socket grouping, active channels, DIMM geometry, and scrub capability.
- Runtime signals: EDAC events are emitted from MCEs plus counter-based CE accumulation; debug logging prints raw register snapshots and injected settings.
- Useful regressions include hidden-bus detection, per-socket multi-controller registration, sysfs injection attribute behavior, and scrub-rate set/get round-trips.
