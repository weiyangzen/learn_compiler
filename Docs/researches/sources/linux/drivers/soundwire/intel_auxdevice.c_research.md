# Research: sources/linux/drivers/soundwire/intel_auxdevice.c

## Purpose
`intel_auxdevice.c` is the Intel SoundWire auxiliary link driver. It probes one auxiliary device per SoundWire link, wires Cadence and SoundWire bus structures to Intel generation ops, reads Intel firmware properties, starts/stops the bus, registers DAIs/debugfs, manages runtime/system PM, handles wake events, and supplies Intel master operations to the core bus.

## Important APIs and Data Structures
- `sdw_intel_ops` is the SoundWire master-ops table used by the core bus.
- `intel_link_probe()`, `intel_link_startup()`, and `intel_link_remove()` are the auxiliary device lifecycle functions.
- `intel_suspend_runtime()`, `intel_resume_runtime()`, `intel_suspend()`, `intel_resume()`, and `intel_pm_prepare()` implement link PM policy.
- `intel_link_process_wakeen_event()` handles parent wake events by disabling wake and requesting resume.
- `sdw_master_read_intel_prop()` reads Intel-specific ACPI/fwnode fields into `struct sdw_intel_prop`.
- `intel_get_device_num_ida()` and `intel_put_device_num_ida()` reserve high device numbers for wake-capable peripherals.

## Control Flow
Probe allocates `struct sdw_intel`, initializes the embedded Cadence bus, validates the link ID against hardware link count, probes Cadence, sets SoundWire master ops and bandwidth computation, publishes the Cadence pointer as auxiliary driver data, and calls `sdw_bus_master_add()`. Startup applies module flags, decides multi-link mode, powers the link, registers DAIs, creates debugfs, enables runtime PM unless disabled, starts the bus, applies clock-stop quirks, and idles the link if allowed.

Property reading first calls generic MIPI DisCo reading, then parses Intel-specific clock, quirk, and timing fields. Master operations route message transfers to Cadence, bank-switch callbacks to generation ops, BPT callbacks to generation ops, and device-number assignment through Intel wake-capable policy.

Runtime suspend chooses between teardown, bus-reset clock stop, and normal clock stop based on `clock_stop_quirks`. Runtime resume reverses that choice with the matching power-up and bus-start path. System suspend disables runtime PM to avoid races, stops the bus when active, and handles already-suspended clock-stop corner cases. System resume restarts from reset and re-enables runtime PM.

## Dependencies
This file depends on the auxiliary bus, Cadence master helpers, SoundWire bus core, ACPI/fwnode property APIs, runtime PM, ASoC registration through generation ops, and Intel hardware operation wrappers from `intel.h`. It also uses DMI ADR overrides and wake-capable part tables.

## Integration Points
- `intel_init.c` creates the auxiliary devices that bind to this driver.
- `intel.c` and `intel_ace2x.c` supply the generation-specific hardware ops in `link_res->hw_ops`.
- `intel_bus_common.c` is reached through wrapper callbacks for start/stop and bank switching.
- SoundWire core calls `sdw_intel_ops` for transfers, property reads, device numbering, and bank switches.
- Parent DSP/audio drivers receive stream callbacks via `link_res->ops`.

## Risks
- `intel_prop_read()` ignores return codes from both generic and Intel property readers, so missing firmware properties may be masked until later hardware setup.
- Runtime PM behavior is heavily influenced by module flags and clock-stop quirks; invalid combinations can leave links active, inaccessible, or unable to wake.
- Device-number allocation uses a global IDA for wake-capable peripherals, so leaks or missed frees affect all links.
- `pm_runtime_resume(bus->dev)` in startup and child resume loops can hide ordering issues between master and slave devices.
- Wake-capable part IDs hard-code policy outside firmware, requiring updates for new parts.

## Test and Build Signals
Build requires auxiliary bus, SoundWire Intel, Cadence, ACPI/fwnode, and PM support. Probe success is indicated by `sdw_bus_master_add()` completing and the auxiliary driver binding as `soundwire_intel.link`. Runtime testing should cover disabled BIOS links, module flag combinations, wake-capable device enumeration, system suspend/resume, runtime suspend/resume for each clock-stop quirk, and BPT callback availability on ACE2.x.
