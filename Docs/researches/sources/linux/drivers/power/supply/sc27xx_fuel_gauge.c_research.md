# Research: sources/linux/drivers/power/supply/sc27xx_fuel_gauge.c

## Purpose
`sc27xx_fuel_gauge.c` is a Spreadtrum SC27XX PMIC Fuel Gauge Unit driver. It measures voltage/current/coulomb count through PMIC registers, calculates capacity using OCV tables and coulomb counting, handles low-voltage capacity calibration, exposes battery properties, and supports battery-detect GPIO interrupts.

## Important APIs and Data Structures
- `struct sc27xx_fgu_data` stores parent regmap, device, power supply, register base, lock, GPIO/IIO channels, battery calibration data, OCV/resistance tables, ADC conversion factors, capacity state, and presence state.
- Conversion helpers map ADC units to current/voltage and voltage to ADC thresholds.
- Capacity helpers include boot-capacity derivation, coulomb counter set/get, capacity-to-coulomb conversion, OCV compensation, and calibration.
- `sc27xx_fgu_desc` exposes status, health, present, temperature, capacity, voltage/current variants, charge voltage, energy full design, calibrate, and charge now.
- PM callbacks enable/disable low-voltage and coulomb-delta interrupts around suspend/resume.

## Control Flow
- `sc27xx_fgu_probe()` obtains parent regmap, register base, calibration resistor property, IIO channels (`bat-temp`, `charge-vol`), battery-detect GPIO, registers the battery supply, initializes hardware, installs a disable action, and requests FGU and GPIO IRQs.
- `sc27xx_fgu_hw_init()` reads battery info, copies OCV/resistance tables, reads efuse calibration, enables module/RTC clock, clears interrupts, programs low-overload and coulomb-delta thresholds, computes boot capacity, and seeds the coulomb counter.
- Property reads lock the driver, fetch register/IIO values, convert units, and query named charger supplies for status.
- FGU interrupt clears status and recalibrates low-capacity behavior on low-overload events.
- Battery-detect IRQ updates `bat_present` and notifies power_supply.

## Dependencies
- Platform device, parent PMIC regmap, IIO consumers, nvmem cell `fgu_calib`, GPIO consumer/IRQ, power_supply battery-info helpers, OF, PM sleep.
- Compatible string is `sprd,sc2731-fgu`.
- Charger status depends on supplies named `sc2731_charger`, `sc2720_charger`, `sc2721_charger`, or `sc2723_charger`.

## Integration Points
- Consumes battery description tables from firmware or helper providers, including OCV and optional temperature resistance tables.
- Integrates with SC27XX chargers through power_supply name lookup.
- Exposes writable `CAPACITY`, `CALIBRATE`, and `ENERGY_FULL_DESIGN` for calibration/state adjustment.
- Uses always-on PMIC user-area registers to preserve boot mode and last capacity across power cycles.

## Risks
- Charger status lookup iterates all names and returns the last successful result; multiple matching supplies could override each other.
- Initialization depends on complete battery info, IIO channels, nvmem calibration, and GPIO; any missing dependency fails probe.
- Several capacity recalibration paths adjust internal counters based on OCV thresholds, so table accuracy is critical.
- Writable calibration properties alter persisted capacity or design-capacity state directly, so user-space misuse can skew future capacity reporting.

## Test/Build Signals
- Build signal is `module_platform_driver(sc27xx_fgu_driver)` with PM ops.
- Runtime validation should cover efuse calibration math, first-power-on vs retained-capacity paths, battery-detect GPIO transitions, low-voltage IRQ calibration, suspend/resume interrupt programming, and status integration with the charger driver.
