# Research: sources/linux/drivers/hwtracing/intel_th/msu.c

## Purpose
`msu.c` implements the Intel TH Memory Storage Unit output driver for MSC devices. It manages trace buffers, exposes output character-device operations, supports single and multiblock capture modes, handles interrupts for window switching, and provides a pluggable MSU buffer-provider API.

## Important APIs/data structures
- `struct msc` is the per-output state: register bases, buffer provider, window lists, single buffer, current/switch windows, user/mmap counts, mode, IRQ capability, and configuration flags.
- `struct msc_window` models a multiblock window with scatterlist storage and `READY/INUSE/LOCKED` lockout state.
- `struct msc_iter` reads buffered multiblock data in logical oldest-to-newest order.
- `intel_th_msu_buffer_register()` / `unregister()` export named buffer providers.
- `intel_th_msc_window_unlock()` lets a provider return a locked window to hardware rotation.

## Control flow
Probe maps MSU registers, sets the MSC index from the output ID, records quirks, initializes the default mode, and installs sysfs attributes. Users choose `mode`, allocate `nr_pages`, and toggle output `active`. Activation configures the buffer address, mode, wrap/burst fields, MINTCTL interrupts, GTH tracing, and optional provider activation. On multiblock interrupts, the driver locks the completed window, switches to the next ready window, and notifies the provider. If the next window is locked, it either stops tracing or waits for unlock. Reads and mmap are allowed only while tracing is disabled.

## Dependencies
It depends on Intel TH core trace helpers, `msu.h` register/block definitions, DMA/scatterlist APIs, runtime PM through the core, optional x86 cache attribute helpers, sysfs, file operations, and IRQ fanout from `core.c`.

## Integration points
GTH calls `wait_empty()` during stop. The core dispatches `/dev/intel_th*/msc*` opens to these file operations. Buffer-provider modules such as `msu-sink.c` register by name and are selected through the MSC `mode` attribute.

## Risks
The `user_count` state machine protects buffer lifetime; incorrect transitions can allow free while read/mmap/trace users exist. Multiblock window lockout must coordinate IRQ, provider callbacks, and sysfs changes. Hardware timeout paths are mostly diagnostic. The probe path appears to set `do_irq` when the second IRQ resource is absent, so IRQ capability assumptions deserve review against the intended resource indexing.

## Test/build signals
Build with Intel TH MSC support and public MSU buffer API users. Runtime signals include `wrap`, `mode`, `nr_pages`, `win_switch`, and `stop_on_full` sysfs behavior; successful single-mode read/mmap after capture; multiblock interrupt-driven window switching; and no buffer-free warnings on remove.
