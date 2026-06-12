# Research: sources/linux/drivers/bus/mhi/host/init.c

## Purpose
`init.c` builds and tears down the host-side MHI controller object model. It parses controller configuration tables, allocates channel/event/command contexts and DMA rings, wires interrupts, registers the synthetic `mhi` bus controller device, exposes controller sysfs knobs, and provides the probe/remove path for MHI client drivers.

## Important APIs/Data Structures
- Controller registration and lifecycle are centered on `mhi_register_controller()`, `mhi_unregister_controller()`, `mhi_alloc_controller()`, `mhi_free_controller()`, `mhi_prepare_for_power_up()`, and `mhi_unprepare_after_power_down()`.
- Context allocation uses `struct mhi_ctxt`, `struct mhi_ring`, `struct mhi_cmd`, `struct mhi_event`, and `struct mhi_chan`, with helpers such as `mhi_alloc_aligned_ring()`, `mhi_init_dev_ctxt()`, and `mhi_deinit_dev_ctxt()`.
- Configuration parsing flows through `parse_config()`, `parse_ch_cfg()`, and `parse_ev_cfg()`, which transform `struct mhi_controller_config` channel/event tables into runtime objects.
- Driver-model integration is provided by `mhi_alloc_device()`, `mhi_probe()`, `mhi_remove()`, `mhi_match()`, `mhi_uevent()`, and `mhi_bus_type`.
- Sysfs/controller attributes include serial number, OEM public-key hash, `soc_reset`, and optional `trigger_edl`.

## Control Flow
- `mhi_register_controller()` validates controller callbacks and MMIO/IRQ prerequisites, parses the static configuration, initializes locks/workqueues/tasklets, allocates an ID, requests IRQs, and registers the controller device on the `mhi` bus.
- `mhi_prepare_for_power_up()` allocates the shared channel/event/command contexts, discovers BHI/BHIE register windows, and optionally preallocates firmware-dump structures for RDDM support.
- `mhi_init_mmio()` programs the device-visible base addresses for channel, event, and command contexts, then sets up doorbell locations and channel/event register state before later PM code drives the device into `M0`.
- When EE-specific channel devices appear, `mhi_probe()` first forces the controller awake with `mhi_device_get_sync()`, validates required callbacks on the matched `mhi_driver`, and then delegates to the client driver's `.probe`.
- `mhi_remove()` is the inverse path: it wakes waiters, forces channels into suspended/disabled state, resets non-offload channels, runs the client driver's `.remove`, deinitializes channel contexts, and drops any remaining wake references.

## Dependencies
- Depends on the generic Linux device model, workqueues, tasklets, sysfs, DMA-coherent allocation, IRQ management, and IDA allocation.
- Relies on `drivers/bus/mhi/common.h` types/register definitions plus internal PM/event helpers declared in `internal.h`.
- Calls into PM/state code in `pm.c` and event/ring helpers in `main.c`.

## Integration Points
- Controller drivers such as `pci_generic.c` populate `struct mhi_controller` callbacks and invoke `mhi_register_controller()` plus the power-preparation helpers here.
- Client drivers bind through `mhi_bus_type`, with modalias strings emitted by `mhi_uevent()` and name-based matching in `mhi_match()`.
- Optional firmware-loading, RDDM dump capture, and emergency download triggering are surfaced through the prepared BHI/BHIE windows and the `trigger_edl` sysfs attribute.

## Risks
- The file has many allocation and unwind branches across DMA memory, tasklets, IRQs, and synthetic devices; partial-failure cleanup mistakes would leak memory or leave IRQs live.
- Controller/channel device lifetime is subtle: `mhi_release_device()` must clear `mhi_chan->mhi_dev` so later suspend/resume EE recreation can safely instantiate devices again.
- `mhi_probe()` enforces callback contracts at runtime rather than compile time, so an incomplete client driver fails only when a channel is matched.

## Test/Build Signals
- Build-time signals include `CONFIG_MHI_BUS_DEBUG` for debugfs helpers and successful linkage of exported APIs such as `mhi_register_controller()` and `__mhi_driver_register()`.
- Runtime signals include a new `mhiN` controller device under sysfs, optional `trigger_edl`, successful IRQ registration for the BHI interrupt plus event rings, and successful client device creation during SBL or mission-mode transitions.
- Error logs around config parsing, out-of-range register windows, or missing IRQ vectors are early indicators that controller integration is wrong before PM state transitions start.
