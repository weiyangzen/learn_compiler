# Research: sources/linux/drivers/infiniband/hw/hns/hns_roce_common.h

## Purpose
This header provides common register access macros, bitfield helpers, and ROCEE register offsets used by HNS RoCE hardware code.

## Important APIs/Data Structures
- `roce_write()`, `roce_read()`, and `roce_raw_write()` access MMIO registers relative to `dev->reg_base`.
- `roce_get_field()`, `roce_get_bit()`, `roce_set_field()`, and `roce_set_bit()` manipulate little-endian register fields.
- `FIELD_LOC()` plus `hr_reg_*` macros provide typed field access for structures containing little-endian hardware descriptors.
- Register offset definitions cover vendor/GUID/GID/SMAC/QP1C/EQ/doorbell/mailbox/BT/ECC/CMQ/VF interrupt regions.

## Control Flow
The macros expand inline at call sites. Field helpers clear, set, read, or enable specific bit ranges and use compile-time checks to reject multi-dword fields where the macro cannot support them.

## Dependencies
The file depends on `linux/bitfield.h`, endian conversion helpers, MMIO accessors, and descriptor field definitions passed by callers through `FIELD_LOC`. It assumes the device object has a valid `reg_base`.

## Integration Points
Hardware-specific code uses this header to program registers and encode/decode descriptors. `hns_roce_device.h` also uses `FIELD_LOC` for CEQE and AEQE field definitions consumed by event handling.

## Risks
The register offsets are hardware ABI: wrong values cause writes to incorrect device registers. The `hr_reg_*` helpers assume fields fit within one 32-bit word, and misuse on wider fields will trigger build-time failures or incorrect access. Endianness must remain consistent because descriptors are little-endian.

## Test/Build Signals
Build signals include `BUILD_BUG_ON` failures for invalid field definitions. Runtime signals include correct device initialization, mailbox/BT programming, event queue operation, and absence of MMIO-related hardware faults.
