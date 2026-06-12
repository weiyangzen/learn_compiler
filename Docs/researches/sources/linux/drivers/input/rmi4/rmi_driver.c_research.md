# Research: sources/linux/drivers/input/rmi4/rmi_driver.c

## Purpose

This file implements the RMI4 physical device driver. It scans the Page Description Table, creates function devices, reads register descriptors, manages interrupt masks and attention handling, coordinates reset/config/suspend/resume callbacks, and registers the physical RMI driver on the RMI bus.

## Important APIs/Data Structures

- Exported/core APIs include `rmi_free_function_list()`, `rmi_set_attn_data()`, `rmi_find_function()`, `rmi_enable_sensor()`, `rmi_scan_pdt()`, `rmi_read_register_desc()`, `rmi_get_register_desc_item()`, `rmi_register_desc_calc_reg_offset()`, `rmi_register_desc_has_subpacket()`, `rmi_enable_irq()`, `rmi_disable_irq()`, `rmi_driver_suspend()`, `rmi_driver_resume()`, `rmi_probe_interrupts()`, `rmi_init_functions()`, `rmi_register_physical_driver()`, and `rmi_unregister_physical_driver()`.
- `struct pdt_entry` and register descriptor types from `rmi_driver.h` are decoded here.
- `struct rmi_driver_data` from `<linux/rmi.h>` is the per-device core state used for function lists, IRQ masks, input device, and reset/config state.
- `rmi_physical_driver` defines the bus driver callbacks for physical RMI devices.

## Control Flow

- Probe allocates driver data, reads platform/OF settings, performs optional reset/bootloader checks, scans the PDT, probes interrupts, initializes functions, configures input metadata, and enables the sensor.
- PDT scanning walks pages and entries until end markers are found, calling callbacks to count IRQs, perform initial reset discovery, or create function devices.
- Function creation copies PDT fields into `struct rmi_function`, computes IRQ positions, attaches child devices, and registers them on the RMI bus.
- Runtime IRQ handling reads or consumes attention data, masks to enabled IRQ bits, and dispatches nested function IRQs.
- Suspend disables IRQs and calls function suspend callbacks; resume calls function resume callbacks, processes reset/config requests, and re-enables IRQs.
- Removal disables IRQs, removes function sysfs/support objects, unregisters functions, and frees driver data.

## Dependencies

- Depends on the RMI bus APIs from `rmi_bus.h`, descriptor definitions from `rmi_driver.h`, transport read/write/reset ops, IRQ helpers, OF/property parsing, input core, and function handler callbacks.
- F01 support is foundational because sensor enable/reset/config behavior relies on core device control exposed by function 01.
- Uses register descriptor parsing for functions that need variable register layouts.

## Integration Points

- Binds physical `struct rmi_device` instances registered by transport drivers.
- Registers child `struct rmi_function` devices that are then matched by `rmi_bus.c` to function handlers.
- Provides suspend/resume helpers exported for transport drivers to call from bus-specific PM paths.
- Manages IRQ enable/disable state shared between transports, the physical driver, and function handlers.

## Risks

- PDT scanning controls the entire device topology; off-by-one page/address handling can miss functions or create bogus devices.
- IRQ bit accounting spans multiple functions and masks; wrong counts or offsets can route attention to the wrong handler.
- Reset/config request processing is multi-function and must tolerate callbacks requesting another pass.
- Register descriptor parsing is bit-packed and variable-length, making malformed descriptors a risk for offset calculations.
- Bootloader-mode checks can intentionally limit normal initialization, so callers must distinguish firmware-update state from broken probe.

## Test/Build Signals

- Build signal: `rmi_physical_driver` registers through `rmi_register_physical_driver()` and links with bus/function APIs.
- Probe signal: PDT scan logs/functions appear, F01 binds, interrupt masks are allocated, and function devices register.
- Runtime signal: attention IRQs reach the correct function handlers and `rmi_enable_sensor()` clears configured/sleep states.
- PM signal: suspend/resume disable and restore IRQs without losing function configuration.
