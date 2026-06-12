# Research: sources/linux/drivers/mfd/ab8500-core.c

## Purpose
`ab8500-core.c` is the ST-Ericsson AB8500-family MFD core driver. It communicates with the chip through PRCMU ABB accessors, implements ABX500 register operations, creates a hierarchical nested IRQ domain, detects AB8500/AB8505/AB9540/AB8540 variants, exposes sysfs status attributes, and registers variant-specific child devices.

## Important APIs and Data Structures
- PRCMU access wrappers are `ab8500_prcmu_read()`, `ab8500_prcmu_write()`, and `ab8500_prcmu_write_masked()`.
- ABX500 operation callbacks are collected in `ab8500_ops`.
- IRQ state uses variant-specific register-offset arrays: `ab8500_irq_regoffset`, `ab9540_irq_regoffset`, and `ab8540_irq_regoffset`.
- Nested IRQ handling uses `ab8500_irq_chip`, `ab8500_irq_ops`, `ab8500_hierarchical_irq()`, and helper functions for hierarchical latch decoding.
- MFD cell arrays include `ab8500_devs`, `ab9540_devs`, `ab8505_devs`, `ab8540_devs`, cut-specific RTC cells, and `ab8500_bm_devs`.
- Sysfs attributes report chip ID, switch-off status, turn-on status, turn-on status 2, and DBBRSTN.

## Control Flow
Probe allocates `struct ab8500`, gets the platform IRQ, installs PRCMU read/write callbacks, detects the chip version from platform ID or hardware registers, reads the chip revision, configures IRQ table size and latch hierarchy by variant, allocates mask arrays, logs switch-off and turn-on causes, applies an AB9540 charger-connected turn-on override when needed, clears and masks interrupt latches, registers ABX500 ops, initializes the IRQ domain, requests the parent threaded IRQ, and registers variant-specific MFD children plus battery-management cells.

Interrupt handling reads latch hierarchy registers, reads each active latch register, masks out disabled bits, maps falling GPIO lines to their logical rising-line IRQs, and calls `handle_nested_irq()` through the IRQ domain. Mask/unmask updates are batched under `irq_lock` and written to chip mask registers during bus sync unlock.

## Dependencies
- `AB8500_CORE` depends on `ABX500_CORE` and `MFD_DB8500_PRCMU`.
- Uses PRCMU ABB accessors, MFD core, IRQ domains, threaded IRQs, platform devices, OF data, and AB8500-family header helpers.
- ABX500 consumers use the operations registered by this file.
- Child drivers depend on the registered MFD cells and the nested IRQ domain.

## Integration Points
- Registered with `core_initcall(ab8500_core_init)`.
- Platform IDs map names such as `ab8500-core`, `ab8505-core`, `ab9540-i2c`, and `ab8540-i2c` to variant enums.
- `abx500_register_ops()` exposes register access to child devices through the generic ABX500 API.
- Sysfs groups are created on the AB8500 device kobject according to variant and chip revision.
- `ab8500-sysctrl.c` is built with this file and consumes the ABX500 register API for power-off/system-control operations.

## Risks
- The listed source contains apparent duplicated text in `ab8500_handle_hierarchical_line()` and `dbbrstn_show()`, which is a direct compile/source-quality signal.
- `abx500_remove_ops()` is not called in the visible probe/remove lifecycle, and no remove function is registered in the platform driver.
- Some `sysfs_create_group()` return values can overwrite earlier status, and no sysfs cleanup path is visible.
- IRQ mask arrays and offset tables are highly variant-sensitive; wrong table selection misroutes or suppresses interrupts.
- `ab8500_irq_set_type()` accepts all types but performs no hardware configuration, relying on mask logic for GPIO edge handling.

## Test and Build Signals
- Build requires `CONFIG_ABX500_CORE=y`, `CONFIG_AB8500_CORE=y`, and DB8500 PRCMU support.
- Compile should catch the duplicated source fragments if they remain in the active file.
- Probe tests should cover each supported variant, IRQ-domain creation, parent IRQ delivery, MFD child enumeration, sysfs attribute reads, and ABX500 register API calls from a child.
- Suspend testing should ensure `ab8500_suspend()` blocks while transfers are active.
