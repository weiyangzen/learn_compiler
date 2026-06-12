# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-aon-v6.h

## Purpose

This header defines the register offset namespace for the always-on PCS block used by QMP V6 PHYs. It contains the minimal AON control needed by consumers that must address clamp handling separately from the normal PCS block.

## Important APIs/Data Structures

The only exported symbol is `QPHY_V6_PCS_AON_CLAMP_ENABLE`, mapped to offset `0x00`. There are no functions or structs; the header is a compile-time register map.

## Control Flow

There is no executable control flow. Drivers include the header, combine the macro with an MMIO base for the PCS_AON region, and perform reads or writes through their own sequencing logic.

## Dependencies

The file has only an include guard and SPDX metadata. It depends on consumers to provide IO helpers, base-address mapping, and the write values for clamp control.

## Integration Points

The integration point is any QMP V6 PHY driver that maps a PCS_AON register window and needs a stable name for the clamp-enable register. It is intentionally independent of PCIe, USB, and UFS protocol-specific PCS maps.

## Risks

Because the header exposes a single offset, an incorrect region base is the main risk: the macro is only valid relative to a V6 PCS_AON window. Reusing it for a normal PCS or PCS_MISC base would write offset zero in the wrong block.

## Test/Build Signals

Build signal is successful inclusion by a consumer without duplicate guard conflicts. Runtime signal is limited to consumer behavior: clamp toggling should affect the expected always-on V6 PCS control and should not disturb adjacent protocol PCS registers.
