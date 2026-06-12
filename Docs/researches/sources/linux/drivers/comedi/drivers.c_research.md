# Research: sources/linux/drivers/comedi/drivers.c

## Purpose
This is the central Comedi low-level driver support implementation. It owns driver registration, manual and automatic device attach/detach, subdevice allocation and post-configuration, generic instruction helpers, async buffer/event helpers, firmware loading, and legacy I/O-region management.

## Important APIs/Data Structures
- Driver registry: global `struct comedi_driver *comedi_drivers` guarded by `comedi_drivers_list_lock`.
- Device/subdevice allocation helpers: `comedi_alloc_devpriv()`, `comedi_alloc_subdevices()`, `comedi_alloc_subdev_readback()`.
- Attach lifecycle: `comedi_device_attach()`, `comedi_auto_config()`, `comedi_auto_unconfig()`, `comedi_device_detach()`, `comedi_device_detach_locked()`.
- Generic instruction helpers: `comedi_readback_insn_read()`, `comedi_timeout()`, `comedi_dio_insn_config()`, `comedi_dio_update_state()`.
- Async helpers: `comedi_bytes_per_scan[_cmd]()`, `comedi_nscans_left()`, `comedi_nsamples_left()`, `comedi_inc_scan_progress()`, `comedi_handle_events()`.
- Resource/firmware helpers: `comedi_load_firmware()`, `__comedi_check_request_region()`, `comedi_check_request_region()`, `comedi_legacy_detach()`.
- Internal postconfig path: `__comedi_device_postconfig_async()`, `__comedi_device_postconfig()`, `comedi_device_postconfig()`.
- Core objects: `struct comedi_device`, `struct comedi_subdevice`, `struct comedi_async`, `struct comedi_cmd`, `struct comedi_driver`.

## Control Flow
Manual configuration starts in `comedi_device_attach()`: it scans the registered driver list, optionally matches a named board via `comedi_recognize()`, checks that the low-level driver supports legacy `attach`, calls it, then runs `comedi_device_postconfig()` to normalize subdevice callbacks, allocate async state/buffers, assign minors, and mark the device attached. Auto-configured bus drivers enter through `comedi_auto_config()`, which allocates a Comedi minor bound to a hardware `struct device`, calls the low-level `auto_attach`, and then runs the same postconfig pipeline.

Detachment flows through `comedi_device_detach()` or driver unregistration. The detach path cancels active subdevices, invokes the low-level `detach` handler, frees per-subdevice state, readback arrays, async buffers, device-private memory, and releases the associated hardware device reference.

The remainder of the file supplies reusable behavior for low-level drivers. DIO drivers commonly call `comedi_dio_insn_config()` and `comedi_dio_update_state()`. AO drivers reuse `comedi_alloc_subdev_readback()` and `comedi_readback_insn_read()`. Async command drivers rely on byte/scan accounting helpers plus `comedi_handle_events()` to translate low-level interrupt progress into Comedi async events. Bus and legacy drivers use the request-region and firmware helpers during attach.

## Dependencies
- Linux driver/core facilities: `device`, module references, `request_region()`, `free_irq()`, firmware loader, mutexes, rwsems, waitqueues, DMA direction enums.
- Comedi internal APIs from `comedidev.h` and `comedi_internal.h`: buffer allocation, event dispatch, minor allocation, cancel helpers, routing helpers, sample/byte conversions.

## Integration Points
Every low-level Comedi driver integrates with this file either directly or through bus helpers such as `comedi_usb.c` and `comedi_pcmcia.c`. The exported symbols form the primary support ABI that the device drivers in `sources/linux/drivers/comedi/drivers/` depend on. It also feeds `/proc/comedi` and ioctl-driven legacy configuration by maintaining the global driver registry.

## Risks
- Postconfiguration is strict: async-capable subdevices without `do_cmdtest`, missing range tables, or missing instruction handlers are normalized or rejected here, so low-level drivers can fail after partially attaching.
- Manual attach searches by registered board names and module refs; incorrect board tables or missing `attach` implementations produce attach failures that look like configuration problems.
- Resource ownership is split between generic cleanup and low-level `detach`; drivers that allocate unusual resources outside the recognized patterns must free them in `detach`.
- Some helpers assume subdevices stay within classic Comedi limits, for example `comedi_dio_update_state()` only tracks up to 32 output bits in `s->state`.

## Test/Build Signals
- The volume of `EXPORT_SYMBOL_GPL()` entries marks this as shared core infrastructure rather than a leaf driver.
- Healthy build/runtime signals include successful minor allocation, successful postconfig async buffer setup, valid default handler substitution, and correct module ref behavior during attach and unregister.
- Failures during attach usually surface as warnings emitted from this file, making it a key place to inspect when a low-level driver probes but does not finish attaching.
