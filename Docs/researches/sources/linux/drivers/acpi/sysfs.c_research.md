# Research: sources/linux/drivers/acpi/sysfs.c

## Purpose
Builds the ACPI userspace-facing sysfs surface: module parameters for ACPICA debugging/tracing, ACPI table binary exports, optional BERT/CCEL data windows, interrupt/GPE statistics and controls, hotplug-profile toggles, and power-management profile exposure.

## Important APIs/data structures
- Debug parameter helpers under `CONFIG_ACPI_DEBUG`:
  - `param_get_debug_layer()`, `param_get_debug_level()`
  - `param_set_trace_method_name()`, `param_set_trace_state()`
- Table export objects:
  - `struct acpi_table_attr`
  - `struct acpi_data_attr`
  - `acpi_sysfs_table_handler()`
  - `acpi_tables_sysfs_init()`
- Interrupt accounting:
  - global counters `acpi_irq_handled`, `acpi_irq_not_handled`
  - `struct event_counter`
  - `acpi_irq_stats_init()`, `counter_show()`, `counter_set()`
  - masked-GPE boot option parsing via `acpi_gpe_set_masked_gpes()` and `acpi_gpe_apply_masked_gpes()`
- Hotplug sysfs:
  - `acpi_sysfs_add_hotplug_profile()`
  - `enabled_show()` / `enabled_store()`
- Top-level init:
  - `acpi_sysfs_init()`

## Control flow
- Debug parameters:
  - Kernel module params expose ACPICA layer/level bitmaps and method/opcode tracing controls.
  - Trace-state updates temporarily disable tracing before replacing the target method path, then restore tracing.
- Table sysfs:
  - `acpi_tables_sysfs_init()` creates `/sys/firmware/acpi/tables`, `data`, and `dynamic`, walks every installed ACPI table by index, creates per-table binary files, and conditionally exposes associated raw data areas for BERT and CCEL.
  - `acpi_sysfs_table_handler()` adds binary entries for dynamically installed tables.
- Interrupt stats:
  - `acpi_irq_stats_init()` allocates per-GPE/fixed-event counters, installs a global ACPI event handler, creates sysfs attributes such as `gpeXX`, `ff_*`, `sci`, and `error`.
  - `counter_show()` reports counts plus enable/status/mask state.
  - `counter_set()` lets users clear counters and enable/disable/clear/mask/unmask events where supported.
- Hotplug control:
  - `acpi_sysfs_add_hotplug_profile()` instantiates a kobject for a scan handler’s hotplug profile.
  - Writing `enabled` updates handler hotplug state through `acpi_scan_hotplug_enabled()`.
- Init:
  - `acpi_sysfs_init()` sets up table sysfs, creates `/sys/firmware/acpi/hotplug`, adds `force_remove` and `pm_profile`, and returns early on allocation or sysfs creation failure.

## Dependencies
- ACPICA globals and trace facilities such as `acpi_dbg_layer`, `acpi_dbg_level`, `acpi_debug_trace()`, `acpi_get_table()`, `acpi_get_table_by_index()`, event status APIs, and global event handlers.
- ACPI driver core integration through `acpi_scan_hotplug_enabled()` and `to_acpi_hotplug_profile()`.
- Sysfs/kobject infrastructure, module parameter callbacks, bitmap parsing, IO memory mapping, and GPE/event control APIs.

## Integration points
- Serves as the primary userspace observability/control plane for ACPI internals.
- Dynamic table notifications can be connected to ACPICA table event mechanisms via `acpi_sysfs_table_handler()`.
- Hotplug profiles exposed here mirror scan-handler state configured in `scan.c`.
- The `acpi_mask_gpe=` boot parameter bridges boot-time policy into runtime GPE masking.

## Risks
- Userspace can directly toggle GPE/fixed-event state through sysfs, so misuse can suppress wakeups or ACPI notifications.
- Interrupt-stat allocation and sysfs group creation are all-or-nothing enough that partial failures degrade observability.
- Raw table/data binary exports expose firmware contents and memory-mapped error/log buffers directly to userspace.
- `force_remove` remains present only to reject writes, indicating legacy interface compatibility baggage.

## Test/build signals
- Build signals:
  - optional debug-parameter surface under `CONFIG_ACPI_DEBUG`.
  - requires ACPI sysfs root `acpi_kobj` and ACPICA table/event support.
- Runtime signals:
  - sysfs tree creation under `/sys/firmware/acpi`.
  - logs failures when hotplug profiles cannot be added and logs GPE masking actions during boot.
