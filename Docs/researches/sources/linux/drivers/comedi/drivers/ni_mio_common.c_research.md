# Research: sources/linux/drivers/comedi/drivers/ni_mio_common.c

## Purpose

`ni_mio_common.c` is the shared implementation core for National Instruments DAQ-STC based Comedi drivers. It is not a standalone driver module; it is textually included by wrapper drivers such as `ni_pcimio.c` and `ni_mio_cs.c`. Its main job is to translate board descriptors and bus-specific resources into a uniform set of Comedi subdevices covering analog input, analog output, digital I/O, calibration, EEPROM access, routing, RTSI, PFI, counters, and frequency output.

## Important APIs and data structures

- `struct ni_board_struct` is consumed from the including file and drives channel counts, FIFO depths, gain tables, calibration DAC types, register flavor, and optional capabilities.
- `struct ni_private` is allocated by `ni_alloc_private()` and holds lock state, DMA/MITE state, routing tables, register shadow copies, EEPROM buffers, and device-family feature flags such as `is_m_series`, `is_611x`, `is_67xx`, and `is_6143`.
- `ni_E_init()` is the central construction API. It assigns routing tables, allocates subdevices, installs per-subdevice handlers, initializes hardware registers, and sets up DMA-related state.
- `ni_E_interrupt()` is the shared IRQ handler for AI/AO/GPCT/CDIO activity. It acknowledges STC status, synchronizes MITE DMA channels, dispatches AI/AO handlers, and pushes Comedi async events.
- The file defines a large set of per-function helpers for AI/AO command validation and execution (`ni_ai_cmdtest()`, `ni_ai_cmd()`, `ni_ao_cmdtest()`, `ni_ao_cmd()`), DMA channel management, FIFO movement, PFI/RTSI routing, EEPROM/calibration access, and counter integration.
- Range metadata is embedded locally through `ni_gainlkup[]` and the `range_ni_*` tables, which map board gain families to Comedi range tables.

## Control flow

The including bus-specific driver first calls `ni_alloc_private()` and then `ni_E_init()`. `ni_E_init()` rejects mismatched MMIO/PIO mode, attempts to assign NI signal-routing tables, initializes STC clock defaults, allocates `NI_NUM_SUBDEVICES`, and then configures each subdevice slot in a fixed order.

Analog input setup enables instruction mode unconditionally when AI channels exist, and async command mode when an IRQ is present. Analog output follows the same pattern, but async mode also depends on FIFO or MITE DMA support. DIO setup diverges by family: M-series uses separate command/DMA paths and register programming, while older boards use direct STC DIO direction bits. Calibration, EEPROM, serial, RTSI, PFI, frequency output, and GPCT subdevices are then installed and initialized.

At runtime, command submission flows through per-subdevice `do_cmdtest` and `do_cmd` handlers. Those handlers program STC registers, request or release MITE channels, configure FIFO/DMA transfer rules, and rely on `ni_E_interrupt()` to drain or refill hardware state. Teardown is minimal in this file: `mio_common_detach()` only destroys the GPCT device, leaving wrapper drivers to free IRQs, DMA rings, PCI/MITE objects, and mappings.

## Dependencies

- Linux kernel facilities: interrupts, scheduling, delays, MMIO/PIO register access, and spinlocks.
- Comedi core interfaces: subdevice allocation, async command machinery, instruction handlers, digital I/O helpers, readback allocation, and callback/event delivery.
- `comedi_8255` support for optional 8255-backed digital I/O subdevices.
- `mite.h` abstractions for DMA ring allocation, DMA channel reservation, DMA synchronization, and PCI-side transport.
- `ni_routes` support through `ni_assign_device_routes()`, `ni_get_valid_routes()`, and the device-level routing callback wiring established inside `ni_E_init()`.
- Counter support via `ni_gpct_device_construct()` and `ni_tio_*` APIs.

## Integration points

- Wrapper drivers must provide `struct ni_board_struct` tables, allocate any bus-specific resources, and call `ni_alloc_private()` followed by `ni_E_init()`.
- `ni_pcimio.c` integrates the full MMIO/MITE/DMA path and shares `ni_E_interrupt()` as the registered PCI interrupt handler.
- `ni_mio_cs.c` reuses the same core over PCMCIA I/O resources and also registers `ni_E_interrupt()`.
- When routing tables are available, `ni_E_init()` publishes `dev->insn_device_config` and `dev->get_valid_routes`, which exposes higher-level NI signal naming to Comedi clients and to the GPCT constructor.
- The file directly determines the subdevice layout expected by wrapper drivers when they later install `buf_change` hooks or free specific DMA rings by index.

## Risks

- The file is large and highly stateful; many helpers communicate through `devpriv` flags and register shadow copies, so family-specific regressions can be introduced far from the wrapper driver that exposes them.
- The IRQ path multiplexes AI, AO, GPCT, and M-series CDIO handling in one handler. Incorrect acknowledgement or locking could starve one path or lose async events on another.
- DMA support is tightly coupled to MITE ring/channel state and optional per-subdevice async enablement. Partial setup failures can leave complex cleanup requirements for the wrapper driver.
- Routing is optional. If `ni_assign_device_routes()` fails, device operation continues but global NI route names and device-config routing support disappear, which could cause feature gaps that are not obvious to users.
- The file uses compile-time inclusion rather than normal linkage, so symbol visibility and behavior depend on macros such as `PCIDMA` set by the including translation unit.

## Test/build signals

- The file is intended for inclusion, not separate compilation; the opening comment explicitly states it is meant to be included by drivers like `ni_atmio.c` or `ni_pcimio.c`.
- Build-time behavior changes under `#ifdef PCIDMA`, which selects MMIO register access and enables additional DMA-backed subdevice paths.
- Module registration is not present here; successful build/use depends on the including driver exposing the final `struct comedi_driver` and bus driver tables.
- In-source comments flag known risk areas, including partially tested PCI-6143 support and historical interrupt-cleanup issues, which are useful signals when prioritizing validation.
