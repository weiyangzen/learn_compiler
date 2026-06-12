# Research: sources/linux/drivers/bus/hisi_lpc.c

## Purpose
Implements the Hisilicon LPC host controller as an indirect Logical PIO provider. It translates Linux port-I/O operations into LPC controller cycles and enumerates child devices from either ACPI or device tree.

## Important APIs/data structures
- `struct hisi_lpc_dev`: controller state with a cycle spinlock, MMIO base, and registered logic-PI/O range.
- `struct lpc_cycle_para`: describes per-operation cycle width and addressing mode.
- Logic PIO callbacks:
  - `hisi_lpc_comm_in()`, `hisi_lpc_comm_out()`
  - `hisi_lpc_comm_ins()`, `hisi_lpc_comm_outs()`
- Core hardware helpers:
  - `wait_lpc_idle()`
  - `hisi_lpc_target_in()`
  - `hisi_lpc_target_out()`
- ACPI enumeration helpers:
  - `hisi_lpc_acpi_set_io_res()`
  - `hisi_lpc_acpi_add_child()`
  - `hisi_lpc_acpi_remove()`

## Control flow
- Probe allocates controller state, maps the LPC MMIO window, allocates/registers a `logic_pio_hwaddr` range, then enumerates children:
  - ACPI path: translate ACPI child I/O resources into logical PIO addresses and instantiate known child platform devices like IPMI or `serial8250`.
  - DT path: call `of_platform_populate()`.
- Single or repeated port operations call into Logical PIO callbacks, which:
  - translate Linux PIO addresses into controller-relative LPC addresses
  - choose same-address vs incrementing-address command mode
  - hold `cycle_lock` across the full transaction
  - program operation length, command, address, and FIFO data
  - trigger the controller and poll for idle/completion
- Stream operations loop over the target helper one data unit at a time.
- Remove undoes child enumeration and unregisters the logic-PI/O range.

## Dependencies
- `logic_pio` infrastructure for indirect port I/O virtualization.
- Platform bus, OF population, and optional ACPI companion APIs.
- `serial_8250` and child platform-device creation for known ACPI HIDs.
- MMIO accessors and spinlock-based serialization.

## Integration points
- Provides an I/O port space backend for LPC-connected devices that expect standard port-I/O semantics.
- ACPI child enumeration maps particular HIDs to Linux platform devices with translated resources.
- DT child devices are delegated to normal OF platform population once the PIO range exists.

## Risks
- All LPC cycles are serialized under one spinlock, so long stream operations can block concurrent access.
- Timeout constants are hardware-tuned comments rather than dynamically derived timing, so silicon variants could behave poorly.
- ACPI resource fixups are firmware-workaround-specific; unknown child resource layouts are only warned about.
- Only a small ACPI HID set is instantiated; unsupported children are discarded.

## Test/build signals
- Being a `builtin_platform_driver`, it is intended for early platform integration rather than optional runtime loading.
- Successful probe logs the registered logical PIO range.
- Failure signals include resource-translation warnings, register-range registration failure, and LPC idle timeout or transaction I/O errors during operation.
