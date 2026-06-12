# Research: sources/linux/arch/powerpc/platforms/44x/sam440ep.c

## Purpose
Board support for the ACube Sam440ep. It is intentionally small: populate standard buses, enable PCI resource reassignment, and register a hard-coded RTC device on I2C bus 0.

## Important APIs/Data Structures
- `sam440ep_of_bus[]`: OF bus match list.
- `sam440ep_probe()`: early PCI flag setup.
- `sam440ep_rtc_info`: `struct i2c_board_info` for an `m41st85` RTC at address `0x68`.
- `define_machine(sam440ep)`: machine descriptor.

## Control Flow
- Device init populates PLB/OPB/EBC devices.
- Early probe enables `PCI_REASSIGN_ALL_RSRC`.
- Separate `machine_device_initcall()` registers RTC board info on I2C adapter 0.

## Dependencies
- OF platform core, UIC interrupts, PCI host support, and I2C board-info registration.

## Integration Points
- Supplements DT-based hardware discovery with explicit RTC registration for hardware that is not fully described by device tree.

## Risks
- Hard-coded I2C bus number and RTC address assume a fixed board layout.
- Minimal board file means most correctness comes from the DT and generic drivers.

## Test/Build Signals
- Build signal is inclusion when `CONFIG_SAM440EP=y`.
- Runtime signals include successful boot, PCI enumeration, and detection of the `m41st85` RTC on bus 0.
