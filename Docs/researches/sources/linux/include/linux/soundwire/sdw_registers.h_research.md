# Research: sources/linux/include/linux/soundwire/sdw_registers.h

## Purpose
This header defines SoundWire 1.2 register addresses, bit masks, banked data-port register macros, interrupt masks, SDCA address encoding helpers, and validation macros.

## Important APIs/data structures
The file is macro-only. It defines register address masks (`SDW_REGADDR`, page masks, register limits), DP0/SCP/DPN register offsets, interrupt bits, clock-stop/system-control bits, base clock encodings, banked frame and data-port register macros, cascaded interrupt layout constants, and `SDW_SDCA_CTL()` plus extraction/flag helpers for SDCA control addresses.

## Control flow
There is no function-level control flow. Drivers use these constants to build register addresses and field values before issuing SoundWire read/write/update operations from the core API.

## Dependencies
It depends on `linux/bitfield.h` and `linux/bits.h` for `GENMASK`, `BIT`, and `FIELD_GET`.

## Integration points
The register definitions are consumed by SoundWire master and slave code that configures interrupts, port preparation, bank switching, clock stop, paging, SDCA controls, and PHY settings.

## Risks
Many registers share addresses for status/control or status/clear semantics; drivers must use the right access direction and write-clear behavior. Banked register macros must use the intended bank. SDCA address macros encode fixed/reserved bits, and invalid generated addresses should be rejected with `SDW_SDCA_VALID_CTL()`.

## Test/build signals
Build signals are macro availability for SoundWire drivers. Runtime signals include correct register programming, expected interrupt clearing, valid SDCA register access, and no accidental writes to reserved fields.
