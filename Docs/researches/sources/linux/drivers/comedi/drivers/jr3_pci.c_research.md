# Research: sources/linux/drivers/comedi/drivers/jr3_pci.c

## Purpose
This file implements the Comedi PCI driver for JR3 force/torque sensor boards. It is unusual among the listed drivers because most of its complexity is firmware loading and a timer-driven sensor initialization state machine rather than direct interrupt-driven acquisition.

## Important APIs/data structures
- `struct jr3_pci_subdev_private` stores per-sensor MMIO pointers, dynamic range tables, retry counters, and polling state.
- `enum jr3_pci_poll_state` defines the sensor bring-up sequence from detection through transform/full-scale/offset programming.
- `jr3_check_firmware()`, `jr3_write_firmware()`, and `jr3_download_firmware()` parse and download the external `jr3pci.idm` firmware image.
- `jr3_pci_poll_subdevice()` is the core state machine that waits for a valid sensor, applies a transform, sets full scales, and initializes offsets.
- `jr3_pci_ai_read_chan()` and `jr3_pci_ai_insn_read()` expose filtered force/moment/vector data plus model and serial values.

## Control flow
`jr3_pci_auto_attach()` identifies the board variant, enables PCI, validates BAR0 size against the number of sensor blocks, maps MMIO, allocates one AI subdevice per sensor block, and associates each subdevice with a `struct jr3_sensor` view into MMIO. It then resets each DSP block, loads firmware into all blocks with `comedi_load_firmware()`, prints firmware copyright after a short sleep, and starts a periodic timer.

The periodic timer calls `jr3_pci_poll_dev()`, which polls each subdevice when its minimum delay has expired. `jr3_pci_poll_subdevice()` advances the state machine: detect a live sensor, wait up to roughly 10 seconds for offset stabilization, install a zero transform, copy maximum full scales into the active full-scale registers, switch to offset table 0, write zero offsets, and finally enter `state_jr3_done`. Only once this state is reached does `jr3_pci_ai_insn_read()` return data; otherwise it returns `-EAGAIN`.

## Dependencies
- Linux PCI, timers, jiffies, delays, slab allocation, and hex parsing helpers.
- Comedi PCI helpers and firmware-loading support.
- `jr3_pci.h` for the MMIO layout, bit definitions, and helper accessors.

## Integration points
- Registered through `module_comedi_pci_driver()`.
- Requires external firmware `comedi/jr3pci.idm` declared by `MODULE_FIRMWARE`.
- Exposes one `AI` subdevice per sensor processor on the board, with channel-specific range/maxdata tables built at runtime.

## Risks
- Functional availability is delayed by asynchronous polling; users see `-EAGAIN` until the sensor is stable and initialization completes.
- Sensor communication faults (`watch_dog`, `watch_dog2`, `sensor_change`) force the state machine back to polling mode.
- Correctness depends heavily on the on-card memory layout in `jr3_pci.h` and on the external firmware format.
- No interrupt-driven data path exists; freshness depends on the hardware-updated MMIO image and timer-driven initialization only.

## Test/build signals
- Header status is `works`.
- The driver performs several attach-time integrity checks: BAR length validation, firmware format validation, and per-board subdevice sizing.
- There are no dedicated tests; runtime observability comes from debug logs and clear failure returns on firmware/sensor problems.
