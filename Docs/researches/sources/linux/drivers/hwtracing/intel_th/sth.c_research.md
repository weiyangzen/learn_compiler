# Research: sources/linux/drivers/hwtracing/intel_th/sth.c

## Purpose
`sth.c` implements Intel TH Software Trace Hub support as an STM device. It maps STH registers and software channel MMIO, translates STM packet callbacks into STP packet MMIO writes, and links STM masters to Intel TH output routing.

## Important APIs/data structures
- `struct sth_device` stores STH register base, channel window, physical channel address, STM metadata, device pointer, and software master count.
- `sth_stm_packet()` is the STM packet callback that writes global, master-error, flag, user, and data packets.
- `sth_stm_mmio_addr()` exposes physically contiguous channel windows for mmap.
- `sth_stm_link()` calls `intel_th_set_output()` to route the selected master.

## Control flow
Probe maps the STH register window and software channel resource, initializes `stm_data` callbacks and MMIO size, reads STH capability registers for master/channel ranges, registers with the STM core, and stores private data. Packet writes choose the correct STH register or channel field based on packet type and timestamp/marked flags. Remove unregisters the STM device.

## Dependencies
It depends on Intel TH core routing, Linux STM framework, MMIO helpers, and local `sth.h` layout definitions.

## Integration points
The Intel TH core instantiates this source device. The STM core exposes `/dev/stm*`, configfs policies, and source links, while STH's link callback ensures Intel TH routes a source master to an output.

## Risks
Packet size is rounded down to a power of two and capped on 32-bit builds; callers must tolerate short writes. `sth_stm_mmio_addr()` only returns mmapable addresses when both start and requested length are page-aligned. Master arithmetic depends on capability registers and STM policy ranges.

## Test/build signals
Build requires STM core support and Intel TH. Runtime signals include successful `stm_register_device()`, valid `masters`/`channels` sysfs values, policy-based writes through `/dev/stm*`, and output routing changes through GTH `set_output()`.
