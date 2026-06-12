# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalHWImg8723B_MAC.c

## Purpose
Contains generated RTL8723B MAC register hardware image data and a loader that writes the MAC initialization table through ODM configuration helpers.

## Important APIs and Data Structures
`ODM_ReadAndConfig_MP_8723B_MAC_REG` is the exported loader. `Array_MP_8723B_MAC_REG` stores byte-sized MAC register settings as 32-bit offset/value pairs. `CheckPositive` mirrors the generated conditional-table matcher used in the BB/RF hardware image files and checks `struct dm_odm_t` hardware identity fields.

## Control Flow
The loader walks the array two words at a time. Plain entries are written through `odm_ConfigMAC_8723B(pDM_Odm, offset, (u8)value)`. Conditional entries use `CheckPositive` and the generated `READ_NEXT_PAIR`/`COND_*` protocol to either skip unmatched entries or emit matched entries until the end of the conditional block.

## Dependencies
The file includes `linux/kernel.h` and `odm_precomp.h`. It depends on `struct dm_odm_t`, bit macros, condition macros, `ARRAY_SIZE`, and `odm_ConfigMAC_8723B`.

## Integration Points
Called from the MAC/HAL initialization path for RTL8723B. It configures many MAC registers in the 0x02f, 0x04e, 0x428-0x46x, 0x500-0x55x, 0x600-0x66x, 0x700, 0x765, and 0x76e ranges, some of which are also touched by BT coexistence setup.

## Risks
The table is generated and hardware-specific; manual changes can break MAC timing, aggregation, coexistence, or queue behavior. Conditional parsing is sensitive to alignment. The loader casts values to `u8`, so table entries must only intend byte writes.

## Test and Build Signals
Build signals are successful macro/helper resolution. Runtime signals are normal MAC initialization, functioning transmit/receive queues, and no later coexistence conflict from defaults such as 0x765/0x76e being overwritten at the wrong time.
