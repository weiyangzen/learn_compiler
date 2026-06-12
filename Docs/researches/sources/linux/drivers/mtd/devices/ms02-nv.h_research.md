# Research: sources/linux/drivers/mtd/devices/ms02-nv.h

## Purpose
This header documents and defines the MS02-NV memory map, firmware-reserved offsets, CSR bits, magic values, slot size, and private per-device state used by `ms02-nv.c`.

## Important APIs/Data Structures
- Offset constants: `MS02NV_CSR`, `MS02NV_DIAG`, `MS02NV_MAGIC`, `MS02NV_VALID`, and `MS02NV_RAM`.
- Status/magic constants: `MS02NV_CSR_BATT_OK`, `MS02NV_CSR_BATT_OFF`, `MS02NV_ID`, and `MS02NV_VALID_ID`.
- Size decoding constants: `MS02NV_DIAG_SIZE_MASK`, `MS02NV_DIAG_SIZE_SHIFT`, and `MS02NV_SLOT_SIZE`.
- `typedef volatile u32 ms02nv_uint` for raw device words.
- `struct ms02nv_private`, carrying the MTD list link, resource pointers, and mapped address/size fields.

## Control Flow
The header has no runtime control flow. It supplies constants used during probe, resource carving, and MTD read/write offset translation.

## Dependencies
- Linux resource and MTD declarations.
- The including source must supply architecture mapping and I/O access semantics.

## Integration Points
- Included by `ms02-nv.c` to keep hardware layout details separate from the driver logic.
- The `resource` substructure mirrors the driver's module, diagnostic RAM, user RAM, and CSR child resource registrations.

## Risks
- Hardware offsets and magic values are architectural contracts; changing them would break probe or expose firmware-reserved space.
- `MS02NV_DIAG_SIZE_SHIFT` is used as a left shift count, so incorrect interpretation changes device sizing.
- The comments describe firmware battery-valid behavior that the driver does not enforce directly.

## Test/Build Signals
- Build failures would appear as missing structure members or constants in `ms02-nv.c`.
- Runtime validation of these constants happens indirectly when probe finds `MS02NV_ID` and registers an MTD of the expected size.
