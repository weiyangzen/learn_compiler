# Research: sources/linux/include/linux/mfd/mt6397/registers.h

## Purpose

This header defines the MT6397 PMIC register map. It provides symbolic offsets for top-level PMIC controls, clocks, resets, interrupt registers, EFUSE outputs, SPI wrapper, buck regulators, LDO/regulator control blocks, RTC, audio, and other integrated PMIC functions used by the MT6397 MFD family.

## Important APIs/Data Structures

The file consists of `MT6397_*` register-offset macros. Key groups include top identification and control (`MT6397_CID`, `MT6397_TOP_CKPDN*`, `MT6397_TOP_RST_*`, `MT6397_STATUS*`), interrupt control/status (`MT6397_INT_CON0`, `MT6397_INT_CON1`, `MT6397_INT_STATUS0`, `MT6397_INT_STATUS1`), EFUSE windows (`MT6397_EFUSE_DOUT_*`), buck and CPU/GPU regulator blocks (`MT6397_BUCK_CON*`, `MT6397_VCA15_*`, `MT6397_VCORE_*`, `MT6397_VGPU_*`, `MT6397_VPCA7_*`), and additional regulator/audio/RTC-related registers later in the map.

No structs, enums, or function prototypes are declared. The macro namespace is the API consumed by regmap users.

## Control Flow

The header has no direct runtime behavior. It enables control flows in MFD children: top-level probe reads ID/status registers, IRQ code programs `INT_CON*` and reads `INT_STATUS*`, regulator drivers program rail control registers, and other children address functional blocks by their symbolic offsets. The `_SET` and `_CLR` clock/reset macros indicate hardware-supported set/clear write paths.

## Dependencies

The header is self-contained. It is semantically paired with `mt6397/core.h`, whose legacy MT6397 IRQ enum and `struct mt6397_chip` provide the regmap and IRQ state that use these offsets.

## Integration Points

MT6397 MFD parent and child drivers use this register map through the shared PMIC regmap. IRQ integration uses `MT6397_INT_CON*` and `MT6397_INT_STATUS*`; regulator integration uses the rail-specific control-register families; clock/reset and EFUSE access use the top-level constants. The header sits beside newer MediaTek PMIC maps but remains MT6397-specific.

## Risks

The register map is large and offset-sensitive. Any typo in a hex address can cause writes to unrelated PMIC blocks. Some names are legacy and rail-specific, so generic code must not assume that similarly named MT635x registers exist at the same offsets. Consumers also need correct masks and bit definitions from their own code; this header supplies addresses, not complete field semantics.

## Test/Build Signals

Compile-time signals include successful inclusion by MT6397 MFD, IRQ, regulator, RTC, and other child drivers. Runtime signals include reading the expected chip ID, successful IRQ masking/status handling, correct regulator behavior, and no regmap access errors. Hardware smoke tests should include interrupt generation and regulator control on representative MT6397 boards.
