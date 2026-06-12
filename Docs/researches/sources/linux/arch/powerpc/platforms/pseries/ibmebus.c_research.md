# Research: sources/linux/arch/powerpc/platforms/pseries/ibmebus.c

## Purpose
This file implements the IBM eBus platform bus used for GX-bus-based adapters on pSeries. It defines a custom OF-backed bus type, provides simple DMA and IRQ helpers, auto-creates selected devices from the device tree, and exposes sysfs controls to probe or remove bus devices dynamically.

## Important APIs/data structures
Important public APIs are `ibmebus_register_driver()`, `ibmebus_unregister_driver()`, `ibmebus_request_irq()`, `ibmebus_free_irq()`, and the exported `ibmebus_bus_type`. Internally, `ibmebus_create_device()` turns a `device_node` into a `platform_device`, and `ibmebus_dma_ops` provides a simplified direct-mapped DMA model.

## Control flow
At boot, `ibmebus_bus_init()` registers the bus, registers a fake parent device, and auto-creates devices matching `ibmebus_matches` such as `IBM,lhca` and `IBM,lhea`. Driver registration first ensures any matching devices from the driver's OF table exist on the bus, then registers the `platform_driver` against `ibmebus_bus_type`. Bus-level match, probe, remove, and shutdown callbacks dispatch to the driver's OF match table and platform callbacks. Sysfs `probe` and `remove` attributes let users add or remove devices by OF path.

## Dependencies
The file depends on OF platform-device helpers, the Linux device and bus model, IRQ mapping helpers, and a pSeries-specific `asm/ibmebus.h` contract. DMA support is intentionally trivial and uses kernel virtual addresses directly.

## Integration points
It is the bridge between specific GX-bus OF nodes and platform drivers for those devices. The sysfs controls and modalias/devspec attributes integrate it with userspace hotplug and inspection workflows.

## Risks
The DMA model is highly specialized and assumes 64-bit direct addressing semantics valid for this bus. Sysfs-triggered probe/remove by arbitrary OF path is powerful but easy to misuse. The bus auto-creation list is hard-coded for a small set of compatible strings, so unsupported devices rely on drivers to seed creation.

## Test/build signals
`machine_postcore_initcall(pseries, ibmebus_bus_init)` is the activation hook, and `CONFIG_IBMEBUS` controls compilation. Successful runtime signals include the `ibmebus` bus in sysfs, auto-created devices for supported compatibles, working modalias emission, and functioning driver bind/probe/remove behavior.
