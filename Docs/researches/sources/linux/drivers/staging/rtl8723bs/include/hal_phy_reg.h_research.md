# Research: sources/linux/drivers/staging/rtl8723bs/include/hal_phy_reg.h

## Purpose
Provides a small PHY register mask definition used for RF register offset access.

## Important APIs/Data Structures
The only substantive macro is `bRFRegOffsetMask`, set to `0xfffff`, documented as the mask used by PutRFReg/GetRFReg-style operations.

## Control Flow
There is no control flow. Consumers apply `bRFRegOffsetMask` when preparing masked RF register reads or writes.

## Dependencies
Depends on the broader PHY/HAL register access code for meaning. No includes are present in this header.

## Integration Points
Used by 8723B PHY and RF access code together with `PHY_QueryRFReg_8723B` and `PHY_SetRFReg_8723B` declarations.

## Risks
The mask width encodes hardware register layout. A wrong mask can truncate or over-select register bits. Because the header is tiny, misuse is likely to appear only through runtime RF misconfiguration.

## Test/Build Signals
Compile signal is inclusion without duplicate definitions. Runtime signal is correct RF register access under PHY initialization and channel changes.
