# Research: sources/linux/drivers/staging/rtl8723bs/hal/HalHWImg8723B_MAC.h

## Purpose
Declares the RTL8723B generated MAC register loader.

## Important APIs and Data Structures
The single public API is `ODM_ReadAndConfig_MP_8723B_MAC_REG(struct dm_odm_t *pDM_Odm)`, which loads generated MAC register settings from `HalHWImg8723B_MAC.c`.

## Control Flow
The header has no executable flow. It participates in the broader HAL initialization sequence by making the MAC table loader visible to callers.

## Dependencies
The header expects `struct dm_odm_t` to be declared before inclusion and protects itself with `__INC_MP_MAC_HW_IMG_8723B_H`.

## Integration Points
Used by ODM/HAL setup code for RTL8723B MAC initialization. It pairs with the generated table source file.

## Risks
Include order matters because the header does not include the type definition for `struct dm_odm_t`. Any signature drift between the header and source would break initialization callers.

## Test and Build Signals
Build signals are clean compilation of the MAC initialization caller and source. Runtime signal is that `ODM_ReadAndConfig_MP_8723B_MAC_REG` is invoked before dependent MAC/coexistence behavior expects initialized registers.
