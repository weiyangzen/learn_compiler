# Research: sources/linux/include/linux/ehl_pse_io_aux.h

## Purpose
Provides the small auxiliary-device contract for Intel Elkhart Lake PSE I/O devices, naming the parent function and child functions and carrying memory/IRQ resources.

## Important APIs/Data Structures
String constants are `EHL_PSE_IO_NAME`, `EHL_PSE_GPIO_NAME`, and `EHL_PSE_TIO_NAME`. `struct ehl_pse_io_data` contains one `struct resource mem` and an IRQ number.

## Control Flow
Producer code packages MMIO and IRQ data into `ehl_pse_io_data` and creates auxiliary devices named by the constants. Child drivers bind by name and consume the resource payload.

## Dependencies
Includes `linux/ioport.h` for `struct resource`.

## Integration Points
Connects Intel PSE I/O discovery code with GPIO and PPS/TIO auxiliary drivers.

## Risks
The structure is minimal, so any future resource expansion needs ABI coordination between auxiliary producer and consumers. Name mismatches prevent driver binding.

## Test/Build Signals
Build signals include drivers including this header under Intel PSE configs. Runtime signals are auxiliary-device enumeration, correct MMIO mapping, and IRQ delivery for GPIO/PPS child devices.
