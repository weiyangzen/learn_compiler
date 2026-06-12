# Research: sources/linux/arch/powerpc/platforms/powernv/vas.c

## Purpose
This file discovers PowerNV VAS instances from the device tree, allocates their per-chip interrupt resources, creates the per-instance bookkeeping object, and registers the architecture-local VAS platform driver.

## Important APIs/Data Structures
- `DEFINE_MUTEX(vas_mutex)` protects the global VAS instance list.
- `static LIST_HEAD(vas_instances)` stores all discovered instances.
- `static DEFINE_PER_CPU(int, cpu_vas_id)` maps CPUs to VAS ids by chip.
- `init_vas_instance()` performs all per-instance setup.
- `find_vas_instance()` and `chip_to_vas_id()` are lookup helpers used elsewhere.

## Control Flow
`vas_init()` runs as a `device_initcall()`. It registers `vas_driver`, walks all `ibm,vas` nodes, and materializes them as OF platform devices. Each probe calls `init_vas_instance()`.

Instance initialization reads `ibm,vas-id` and `ibm,chip-id`, validates that exactly four resources were provided, and allocates `struct vas_instance`. It records the HVWC BAR, UWC BAR, paste base address, and paste-window-id shift from the platform resources. It then allocates a global XIVE hardware IRQ on the target chip, creates a Linux virq mapping, and captures the XIVE trigger page as `irq_port`.

The function also updates `cpu_vas_id` for CPUs on the same chip, inserts the instance into the global list, and initializes fault handling. If the IRQ path works, it requests a threaded IRQ and sets up the per-instance fault window. Finally it initializes debugfs state and stores the instance pointer in the platform device.

## Dependencies
- OF/platform device infrastructure.
- XIVE IRQ allocation and mapping.
- Internal VAS fault-window and debugfs helpers.
- CPU-to-chip topology helpers.

## Integration Points
- Serves as the entry point for the entire PowerNV VAS subsystem.
- Supplies `find_vas_instance()` to `vas-window.c`.
- Supplies `chip_to_vas_id()` as an exported helper for external users needing per-chip routing.

## Risks
- Some error paths after IRQ allocation or virq mapping return immediately without fully unwinding all partially allocated resources.
- The code treats fault handling as optional for the instance by zeroing `vinst->virq` on setup failure, which changes later user-window behavior instead of failing the whole instance.
- The resource layout contract with device tree is strict; any unexpected resource count or malformed shift value aborts setup.

## Test/Build Signals
- Activated by `device_initcall(vas_init)` and the device-tree `compatible = "ibm,vas"`.
- Uses a platform driver plus explicit OF device creation, so discovery success requires both registration and matching nodes.
- Exported helper `chip_to_vas_id()` indicates callers outside this file are expected.
