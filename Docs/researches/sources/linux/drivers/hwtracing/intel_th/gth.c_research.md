# Research: sources/linux/drivers/hwtracing/intel_th/gth.c

## Purpose
`gth.c` is the Intel Trace Hub Global Trace Hub switch driver. It discovers output port types, creates sysfs controls for master routing and output parameters, assigns output devices to hardware ports, and starts/stops/switches trace routing.

## Important APIs/data structures
- `struct gth_device` stores the MMIO base, dynamic sysfs attribute groups, per-port `struct gth_output`, master-to-port mappings, and `gth_lock`.
- `struct gth_output` links a GTH port to an `intel_th_output` and tracks configured masters in a bitmap.
- Dynamic `master_attribute` and `output_attribute` objects back `/masters/*` and `/outputs/*` sysfs files.
- Driver callbacks implement `assign`, `unassign`, `set_output`, `prepare`, `enable`, `trig_switch`, and `disable`.

## Control flow
Probe maps the GTH register window. In host mode it exits without reset or sysfs capture controls. Otherwise it resets routing, initializes all master mappings to disabled, reads each port type, asks the core to instantiate matching output devices, and creates sysfs groups. Enabling a port programs all masters assigned to that port, updates scratchpad bits, optionally resyncs TSCU, and forces StoreEn. Disabling disconnects masters, stops GTH/output pipelines, and clears scratchpad bits. Window switching uses CTS trigger sequencing, stops without capture-done, then restarts.

## Dependencies
It depends on MMIO accessors, runtime PM, sysfs, spinlocks, bitmaps, `intel_th.h`, and `gth.h` register definitions. It relies on output drivers to provide optional `wait_empty()` hooks.

## Integration points
`core.c` probes this as the `gth` switch. Output drivers are assigned through GTH callbacks. STH uses `set_output()` to choose default routing for masters. Users configure routing through GTH sysfs master/output attributes.

## Risks
Host-debugger ownership is detected through host mode and `SCRPD_DEBUGGER_IN_USE`; ignoring it could disrupt external debug capture. Sysfs writes can reprogram active ports, so spinlock coverage and runtime-PM use matter. Timeouts waiting for PLE or CTS trigger are logged but not fatal, leaving possible stale hardware state.

## Test/build signals
Build requires the Intel TH switch module and local headers. Runtime signals include `gth` binding, creation of `masters` and `outputs` sysfs groups, correct output device enumeration from detected port types, and successful `active` transitions on MSC/PTI outputs.
