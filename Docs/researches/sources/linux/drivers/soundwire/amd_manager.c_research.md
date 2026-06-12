# Research: sources/linux/drivers/soundwire/amd_manager.c

## Purpose
This file implements the AMD SoundWire Manager platform driver. It registers SoundWire master buses, exposes ASoC CPU DAIs, programs AMD ACP SoundWire registers, handles command transfers and slave status interrupts, and manages runtime/system power transitions.

## Important APIs and Data Structures
- `struct amd_sdw_manager` is the main driver context from `<linux/soundwire/sdw_amd.h>`, containing bus, MMIO pointers, instance, revision, port counts, work items, runtime state, and DAI runtime pointers.
- `amd_sdw_ops` provides SoundWire master operations: property read, message transfer, and ping-status read.
- `amd_sdw_port_ops` provides data-port parameter, transport-parameter, and channel-enable programming callbacks.
- `amd_sdw_dai_ops` connects ASoC DAI operations to SoundWire stream APIs.
- `amd_pm` provides prepare, system suspend, runtime suspend, and runtime resume callbacks.

## Control Flow
Probe maps the ACP MMIO resource, derives the per-manager register window from the instance, initializes the `sdw_bus` callbacks, chooses port counts based on ACP revision and instance, allocates the port-offset map, sets the master clock, registers the SoundWire master bus, registers CPU DAIs, stores driver data, and initializes interrupt/status work items.

Startup is invoked externally by `amd_init.c`. `amd_sdw_manager_start()` initializes clock control, resets the manager, enables SoundWire interrupts, enables the manager, sets frame shape, and enables runtime PM unless firmware marked the link disabled.

Message transfers run through `amd_sdw_xfer_msg()`: optional SCP address paging is programmed, each byte command is encoded into AMD immediate command registers, completion is polled, ACK/NACK/timeout is converted to a SoundWire command response, and read data is copied back.

Interrupt work reads state-change registers, handles wake events, ping-request events, or explicit status updates, schedules slave-status processing, and clears status registers. Slave status work calls `sdw_handle_slave_status()` and loops around device-0 enumeration cases.

Stream setup uses ASoC `hw_params` to build an `sdw_stream_config`, add one master port to the SoundWire stream, and later remove it in `hw_free`. Parameter computation assigns port offsets, master transport parameters, and slave parameters through `sdw_compute_slave_ports()`.

Power management supports clock-stop and power-off modes. Suspend paths disable wake/status handling, enter SoundWire bus clock stop, optionally deinitialize the manager, and mark ACP70+ device state D3. Resume exits clock stop or reinitializes hardware, clears slave status after master reset, and marks D0.

## Dependencies
The file depends on the SoundWire bus core, ASoC DAI registration, runtime PM, ACP revision constants and structures from public AMD headers, register definitions in `amd_manager.h`, and the shared `amd_updatel()` helper.

## Integration Points
- Platform device name is `"amd_sdw_manager"`, created by `amd_init.c`.
- `sdw_bus_master_add()` integrates the manager with SoundWire core enumeration and slave devices.
- ASoC component registration exposes DAIs named `SDW<instance> Pin<id>`.
- Firmware child node properties include `amd-sdw-enable`, `amd-sdw-wakeup-enable`, and `amd-sdw-power-mode`.
- Slave state changes are delegated to `sdw_handle_slave_status()`.

## Risks
- `amd_sdw_compute_params()` uses a static `next_offset[]`, so offsets can persist across manager lifetimes or stream teardown and may not reset when expected.
- Several PM helpers log errors from clock-stop preparation but return `0`, which can hide failed low-power transitions.
- Register array indexing relies on earlier max-port validation; any path that bypasses it can index revision-specific register maps incorrectly.
- Wake and interrupt mask programming touches shared ACP registers and depends on the external lock being valid.
- `amd_resume_runtime()` calls `amd_init_sdw_manager()` without checking its return value in the power-off resume path.

## Test and Build Signals
- Build with `CONFIG_SOUNDWIRE_AMD`, `CONFIG_ACPI`, and `CONFIG_SND_SOC`.
- Probe tests should cover ACP63 and ACP70/71/72 revisions and both manager instances.
- Transfer tests should exercise read, write, paged access, NACK, ignored response, and timeout paths.
- PM tests should cover runtime suspend/resume in clock-stop and power-off modes, with and without wake enabled.
- Audio tests should verify DAI registration, `hw_params`, stream add/remove, and port/channel register programming.
