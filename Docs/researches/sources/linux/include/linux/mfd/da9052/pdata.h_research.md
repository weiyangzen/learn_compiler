# Research: sources/linux/include/linux/mfd/da9052/pdata.h

## Purpose
This header defines platform data for DA9052 PMIC board integration, especially legacy board-file configuration for LEDs, initialization, IRQ/GPIO bases, APM use, and regulator setup.

## Important APIs/data structures
- `DA9052_MAX_REGULATORS` declares 14 regulator slots.
- `struct da9052_pdata` contains optional LED platform data, board init callback, IRQ base, GPIO base, APM-use flag, and an array of regulator init data pointers.

## Control flow
During core probe, board/platform code supplies `struct da9052_pdata`. The DA9052 core may call the `init` callback, assign IRQ/GPIO bases, pass LED data to the LED child, and hand each regulator init-data entry to the regulator child.

## Dependencies
The header forward-declares `struct da9052` but references `struct led_platform_data` and `struct regulator_init_data` without direct includes. It depends on legacy platform data, LED, regulator, GPIO, IRQ, and APM integration paths.

## Integration points
DA9052 MFD core and child cells consume this data to configure regulators, LEDs, GPIO numbering, and IRQ numbering on non-DT or board-file systems.

## Risks
Array order must match the regulator child driver's expected regulator IDs. Missing direct includes make standalone inclusion fragile. Platform callbacks run during probe and can affect hardware state before child drivers bind, so failure handling and ordering are important.

## Test/build signals
Build DA9052 board/platform-data configurations. Runtime checks include successful init callback execution, regulator registration for up to 14 supplies, LED platform data propagation, and correct IRQ/GPIO base allocation.
