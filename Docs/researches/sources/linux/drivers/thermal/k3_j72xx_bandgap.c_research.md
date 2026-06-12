# Research: sources/linux/drivers/thermal/k3_j72xx_bandgap.c

## Purpose
`k3_j72xx_bandgap.c` supports TI J721E/J7200 VTM bandgap sensors. It builds a calibrated ADC-to-temperature table, handles J721E erratum i2128 software trimming when required, initializes VTM threshold hardware, registers thermal zones, and restores hardware state across suspend and resume.

## Important APIs and Data Structures
`struct k3_j72xx_bandgap` owns the device, VTM base, cfg2 base, sensor array, and count. `struct k3_thermal_data` records per-sensor control and status offsets. `struct err_values` stores reference ADC positions and efuse-derived error offsets. `struct k3_j72xx_bandgap_data` marks whether a compatible needs erratum handling. Key helpers are `init_table()`, `prep_lookup_table()`, `get_efuse_values()`, `k3_bgp_read_temp()`, and `k3_j72xx_bandgap_init_hw()`.

## Control Flow
Probe maps the VTM register window and cfg2 window, checks match data, optionally maps efuse registers and detects whether trimming can be skipped, then enables runtime PM. It reads the VTM sensor count, allocates sensor state plus a reference table and global `derived_table`, computes the base polynomial table, applies efuse correction for J721E when needed, fills per-sensor offsets, and initializes hardware threshold registers. It then registers one thermal zone per sensor. Temperature reads sample each status register three times, average the closest pair, and index `derived_table`. Suspend disables runtime PM; resume re-enables runtime PM and reprograms the VTM.

## Dependencies
The driver depends on platform resources, MMIO, runtime PM, thermal OF, hwmon helpers, slab allocation, delay/math helpers, and OF match data. It matches `ti,j721e-vtm` and `ti,j7200-vtm`.

## Integration Points
Thermal zone IDs map directly to VTM sensor IDs. Hardware TSHUT thresholds are programmed through cfg2 registers using ADC codes derived from `MAX_TEMP` and `COOL_DOWN_TEMP`. Efuse resources are only needed on platforms marked with `has_errata_i2128`.

## Risks
`derived_table` is a file-scope pointer, so multiple instances would share it. The erratum correction table is prepared only from sensor 0 error values, which matches the implementation assumptions but makes the efuse layout and sensor ordering important. `k3_j72xx_bandgap_temp_to_adc_code()` returns `mid` after binary search and must only be used after `derived_table` is initialized. Resource ordering in DT is strict: VTM, cfg2, then optional efuse.

## Test and Build Signals
Build coverage requires the K3 J72xx driver, thermal OF, runtime PM, and math64 helpers. Runtime signals include debug output showing whether the workaround is needed, registered thermal zones per sensor, hwmon entries, valid temperatures below `TABLE_SIZE`, and correct threshold programming after resume. Probe failures often point to missing MMIO resources, invalid PM state, thermal-zone registration errors, or allocation failures.
