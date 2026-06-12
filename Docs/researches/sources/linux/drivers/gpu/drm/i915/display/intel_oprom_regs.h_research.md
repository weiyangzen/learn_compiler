# Research: sources/linux/drivers/gpu/drm/i915/display/intel_oprom_regs.h

## Purpose
This register header defines MMIO offsets and bitfields for accessing option ROM related SPI/OROM registers.

## Important APIs/Data Structures
It provides register macros `PRIMARY_SPI_TRIGGER`, `PRIMARY_SPI_ADDRESS`, `PRIMARY_SPI_REGIONID`, `SPI_STATIC_REGIONS`, and `OROM_OFFSET`. It also defines `OPTIONROM_SPI_REGIONID_MASK` and `OROM_OFFSET_MASK`.

## Control Flow
There is no control flow. Consumers use the macros with Intel display/MMIO read-write helpers to locate or trigger option ROM/SPI operations.

## Dependencies
The file depends on `_MMIO`, `REG_GENMASK`, and the broader Intel register definition infrastructure being available before or through inclusion context.

## Integration Points
The header is a low-level register contract for code that needs option ROM information. It is separate from `intel_opregion.c`, which uses PCI OpRegion pointers and firmware mailboxes rather than these SPI macros.

## Risks
Incorrect bit masks or offsets would cause MMIO access to the wrong region or misinterpret option ROM placement. Because this is a pure macro header, validation depends entirely on users and hardware documentation.

## Test/Build Signals
Build signals are macro expansion correctness in any consumer. Runtime signals would come from the code that reads these registers; this header emits none itself.
