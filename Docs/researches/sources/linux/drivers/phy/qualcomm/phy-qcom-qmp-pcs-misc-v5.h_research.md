# Research: sources/linux/drivers/phy/qualcomm/phy-qcom-qmp-pcs-misc-v5.h

## Purpose

This header supplies the QMP V5 PCS_MISC clamp-enable register offset. It is a small generation-specific map for drivers that need clamp handling outside the main PCS block.

## Important APIs/Data Structures

The single public macro is `QPHY_V5_PCS_MISC_CLAMP_ENABLE` at offset `0x0c`. No functions or structs are declared.

## Control Flow

There is no control flow in the header. Any sequencing, such as when to assert or deassert clamp control during PHY power transitions, is entirely implemented by the including driver.

## Dependencies

The file is self-contained and depends on only its include guard. It relies on consumers to know the correct PCS_MISC base for a V5 QMP PHY.

## Integration Points

The macro integrates with V5 QMP PHY code that separates PCS_MISC from protocol-specific PCS blocks. It is not directly included by the listed PCIe driver, which uses PCIe-specific V5 PCS offsets instead.

## Risks

The offset is valid only for QMP V5 PCS_MISC. The main risk is generation drift: V4, V6, or V8 miscellaneous blocks may not keep clamp control at the same offset or may define different behavior.

## Test/Build Signals

Build signal is successful consumer compilation. Runtime signal is correct clamp behavior during suspend, resume, or mode switching without unintended writes to neighboring PCS_MISC registers.
