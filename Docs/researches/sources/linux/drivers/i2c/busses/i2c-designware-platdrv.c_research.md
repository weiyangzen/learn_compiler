# Research: sources/linux/drivers/i2c/busses/i2c-designware-platdrv.c

## Purpose
This file is the platform/ACPI/OF front-end for Synopsys DesignWare I2C controllers. It collects platform resources, clocks, resets, firmware timings, semaphore hooks, and adapter metadata, then invokes the common DesignWare probe path.

## Important APIs/Data Structures
It allocates `struct dw_i2c_dev`, sets flags from match data or properties, maps registers or parent regmap, and fills adapter owner/class/number. `i2c_dw_semaphore_cb_table` optionally includes BayTrail and AMD PSP lock support. Match tables cover OF compatibles `snps,designware-i2c`, `mscc,ocelot-i2c`, `mobileye,eyeq6lplus-i2c`; numerous ACPI IDs; and platform ID `i2c_designware`.

## Control Flow
`dw_i2c_plat_probe()` gets optional IRQ, switching to polling on absent IRQ, allocates state, handles Wangxun parent-regmap mode, acquires optional reset, parses firmware timings, probes semaphore support, configures master/slave mode, obtains clocks, enables clocks, derives SDA hold from timing properties when possible, initializes adapter class, configures PM flags and runtime autosuspend, then calls `i2c_dw_probe()`. Remove resumes runtime PM, unregisters the adapter, disables hardware, disables runtime PM, and unprepares clocks.

## Dependencies
The driver depends on platform resources, ACPI/OF/property APIs, clocks, reset controls, regmap/syscon parent access for special devices, runtime PM, DMI class quirks, and the DesignWare core/master/slave modules.

## Integration Points
This is the normal entry point for non-PCI DesignWare controllers. It connects BayTrail and AMD PSP semaphore helpers to `dw_i2c_dev`, passes PM ops from common code, uses parent regmap for Intel Xe and Wangxun modes, and registers during `subsys_initcall()`.

## Risks
Resource selection varies by model: some devices use MMIO, some parent regmap, and some polling. Optional IRQ absence is treated as polling only for `-ENXIO`, while other IRQ errors abort probe. Runtime PM is expected to be disabled before setup; violating that assumption triggers a warning. Semaphore callback failure other than `-ENODEV` aborts probe.

## Test/Build Signals
Build should cover OF, ACPI, platform IDs, BayTrail/AMD PSP optional configs, and slave-enabled builds. Runtime verification includes MMIO/regmap resource acquisition, clock/reset handling, timing parsing, lock callback installation, adapter registration, autosuspend behavior, and clean removal.
