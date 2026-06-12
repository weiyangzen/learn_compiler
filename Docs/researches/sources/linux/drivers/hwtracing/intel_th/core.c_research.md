# Research: sources/linux/drivers/hwtracing/intel_th/core.c

## Purpose
`core.c` implements the Intel Trace Hub bus and controller core. It owns the `intel_th` bus type, subdevice enumeration, character-device dispatch for output devices, runtime-PM setup, interrupt fanout, and exported helpers used by Intel TH switch, source, and output drivers.

## Important APIs/data structures
- `intel_th_driver_register()` / `intel_th_driver_unregister()` register `struct intel_th_driver` instances on the `intel_th` bus.
- `intel_th_alloc()` builds a controller, registers output char-device major space, requests IRQs, and populates GTH/STH/non-port outputs from the static subdevice table.
- `intel_th_output_enable()` instantiates a matching output device after the GTH discovers a port type.
- `intel_th_trace_enable()`, `intel_th_trace_switch()`, `intel_th_trace_disable()`, and `intel_th_set_output()` are exported integration helpers.
- The static `intel_th_subdevices[]` table describes GTH, MSC, STH, RTIT, PTI, LPP, and DCIH resource windows and output metadata.

## Control flow
Initialization calls `intel_th_debug_init()` and `bus_register()`. A parent transport such as PCI calls `intel_th_alloc()`, which copies MMIO/IRQ resources, creates subdevices, and asks for the hub module. Device probing defers non-hub children until the hub driver is bound, then optionally creates driver sysfs attributes and asks the hub to assign output ports. Output activation via the `active` sysfs attribute pins modules, activates parent transport hooks, prepares the GTH path, and invokes output-specific activation or the default GTH enable path.

## Dependencies
This file depends on the Linux driver core, sysfs, debugfs, IDA allocation, PCI IRQ resources, runtime PM, DMA masks, and local `intel_th.h`/`debug.h` definitions. It expects switch drivers to implement assign/enable/disable and output drivers to provide optional file operations, IRQ handlers, and activation callbacks.

## Integration points
PCI transport code calls `intel_th_alloc()` and `intel_th_free()`. GTH calls `intel_th_output_enable()`. Output drivers call trace enable/switch/disable. STH calls `intel_th_set_output()` for STM links. Users interact through `/dev/intel_th*/...` output nodes and per-output sysfs `port`/`active`.

## Risks
Probe ordering is delicate: non-hub devices defer until the hub is bound. Host mode suppresses normal output enumeration. Removal mutates the controller subdevice array while deleting output children. Output activation relies on module references and runtime-PM balance; missed error unwinding could leak references or leave tracing active.

## Test/build signals
Build coverage comes from `CONFIG_INTEL_TH` and output modules that link against exported symbols. Runtime signals include successful `intel_th` bus registration, subdevice creation, `/dev/intel_th*` nodes, output `active` toggling, GTH assignment logs, and IRQ fanout to MSC output handlers.
