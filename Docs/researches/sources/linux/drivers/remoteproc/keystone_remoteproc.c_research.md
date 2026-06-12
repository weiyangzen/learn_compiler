# Research: sources/linux/drivers/remoteproc/keystone_remoteproc.c

## Purpose
This file implements TI Keystone DSP remoteproc support. It controls DSP reset and boot address programming, maps internal DSP memories, handles vring and exception interrupts, exposes GPIO-based kicks, and registers reserved memory for firmware/rpmsg usage.

## Important APIs/data structures
`struct keystone_rproc` stores device/rproc handles, internal memory descriptors, device-control regmap, reset handle, boot register offset, vring and fault IRQs, kick GPIO, and work item. `struct keystone_rproc_mem` records CPU virtual address, bus address, DSP device address, and size for internal RAMs. The `keystone_rproc_ops` callbacks implement start, stop, kick, and address translation.

## Control flow
Probe requires a DT node and `rproc` alias, derives a default firmware name, allocates the rproc, obtains the syscon boot register, reset, runtime PM, internal memories, interrupts, kick GPIO, optional reserved memory, forces reset if needed, and registers the rproc. Start initializes the vring work item, enables vring and fault IRQs, writes the 1 KiB-aligned boot address, and deasserts reset. The vring IRQ schedules work that processes vring 0 and 1. The exception IRQ reports `RPROC_FATAL_ERROR`. Stop asserts reset, disables IRQs, and flushes work.

## Dependencies
The driver depends on remoteproc core, reset controller, regmap/syscon, runtime PM, GPIO descriptors, IRQs, reserved memory, and platform resources named `l2sram`, `l1pram`, and `l1dram`.

## Integration points
Device tree compatibles include `ti,k2hk-dsp`, `ti,k2l-dsp`, `ti,k2e-dsp`, and `ti,k2g-dsp`. The `ti,syscon-dev` property supplies the boot-address register and offset argument. Remoteproc core uses the custom `da_to_va` translator for both DSP-local and SoC-view internal RAM addresses.

## Risks
Boot addresses must be 1 KiB aligned or start fails. The address translator distinguishes local addresses by comparing against a 16 MiB mask and can fail if resource addresses are unexpected. Kicks silently do nothing if no kick GPIO is available, although probe currently treats GPIO lookup errors as fatal. The workqueue assumes two vrings.

## Test/build signals
Build signals include successful compilation with Keystone, GPIO, reset, PM runtime, syscon, and remoteproc. Runtime signals include default firmware naming from aliases, successful memory zeroing, boot-register writes, reset deassertion, vring IRQ work processing both queues, exception IRQ crash reports, and clean reset/IRQ disable on stop.
