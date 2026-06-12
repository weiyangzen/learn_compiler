# Research: sources/linux/drivers/counter/intel-qep.c

## Purpose
This PCI driver exposes Intel's Quadrature Encoder Peripheral as a generic Counter device. It models one quadrature count, supports runtime enable/disable, max-count programming, spike-filter tuning, and preset-reset mode control.

## Important APIs/Data Structures
- `struct intel_qep` stores the MMIO base, device pointer, enable state, a mutex, and suspend/resume register context.
- `intel_qep_init()` places the peripheral into a known disabled configuration and masks interrupts.
- Counter callbacks expose count reads, fixed quadrature-X4 function, and fixed both-edge synapse actions.
- Count extensions include `enable`, `ceiling`, `preset_enable`, and `spike_filter_ns`.
- PM hooks are defined through `UNIVERSAL_DEV_PM_OPS`.

## Control Flow
- `intel_qep_probe()` enables the PCI function, maps BAR0, initializes hardware, sets up runtime PM state, fills generic Counter metadata, and registers with `devm_counter_add()`.
- Most register accesses are wrapped in `pm_runtime_get_sync()`/`pm_runtime_put()` so reads work even when the device can autosuspend.
- Writes to `ceiling`, `spike_filter_ns`, and `preset_enable` are blocked with `-EBUSY` while the peripheral is enabled, enforcing a configuration-before-run model.
- `enable_write()` toggles the hardware enable bit and pairs it with runtime-PM reference changes so an enabled device stays powered.
- Suspend saves three key registers; resume forces the device disabled, restores configuration-only registers, then restores enable state.

## Dependencies
- Depends on PCI infrastructure, runtime PM, and the generic Counter subsystem.
- Uses plain MMIO register helpers rather than `regmap`.
- Matched by several Intel PCI IDs in `intel_qep_id_table`.

## Integration Points
- Publishes three signals (`Phase A`, `Phase B`, `Index`) and one Counter count into the generic Counter core.
- The extension attributes become sysfs controls through `counter-sysfs.c`.
- There is no watch/event path here; the driver integrates only through state/query operations, not `counter_push_event()`.

## Risks
- Runtime PM return values are not deeply checked in the simple read paths, so failures there could be obscured as stale or partial behavior.
- `spike_filter_ns_write()` converts nanoseconds into clock periods with minimum/maximum rules that userspace must understand; borderline values return `-EINVAL` or `-ERANGE`.
- Configuration mutability depends on `qep->enabled`; any missed synchronization around that flag would expose races, though the mutex covers the writable paths.

## Test/Build Signals
- Built as a PCI driver named `intel-qep`.
- PM integration is a strong runtime signal: suspend/resume correctness matters because register state is explicitly saved and restored.
- Successful probe should yield one count with `enable`, `ceiling`, `preset_enable`, and `spike_filter_ns` attributes.
