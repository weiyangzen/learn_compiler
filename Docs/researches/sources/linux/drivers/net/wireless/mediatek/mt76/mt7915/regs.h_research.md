# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7915/regs.h

## Purpose
This header is the mt7915/mt7916/mt798x register address catalog. It gives the rest of the mt7915 driver symbolic register names, bit masks, field masks, address translation helpers, and revision-dependent offset indirection for MAC, DMA, MCU, conninfra, AFE, A-die, LED, debug, and SoC bring-up blocks.

## Important APIs/data structures
`struct mt7915_reg_desc` groups revision-specific register arrays, offset arrays, and an optional `mt76_connac_reg_map`. `enum reg_rev` indexes runtime register addresses such as interrupt CSR, WFDMA bases, firmware exception state, and WED ring bases. `enum offs_rev` indexes per-generation offsets for TMAC, MDP, AGG, MIB, PLE, and WTBL registers. The core helper macros are `__REG(id)` and `__OFFS(id)`, which expect a local `dev` pointer and dereference `dev->reg`.

The bulk of the file is macro definitions. Important families include MDP receive routing, TMAC timing, DMA control, AGG and ARB knobs, MIB counters, PLE/PSE queue state, WTBL update control, WFDMA interrupt/ring registers, firmware debug registers, conninfra and top reset/power registers, MT798x AFE and A-die SPI/efuse/xtal registers, LED registers, and low-level host/firmware ownership registers.

## Control flow
There is no executable control flow in this header. The logical flow is address construction: base-address macros produce absolute physical addresses, wrapper macros add offsets, and masks are then consumed by code using `mt76_rr`, `mt76_wr`, `mt76_rmw`, `mt76_rmw_field`, and `FIELD_PREP/FIELD_GET`. Runtime selection happens indirectly through the `reg_rev` and `offs_rev` tables populated elsewhere.

## Dependencies
The header depends on Linux bitfield helpers (`BIT`, `GENMASK`, `FIELD_*`) and on mt76 connac register map types. It is included by mt7915 implementation files such as MMIO, MAC, MCU, testmode, debugfs, and MT798x SoC power-up code. Many macros assume mt76 common bases like WFDMA helper macros are visible through surrounding mt7915 headers.

## Integration points
`soc.c` uses the MT798x conninfra, AFE, A-die, SPI, sleep-protect, top, and reset macros for integrated WMAC bring-up. `testmode.c` uses AGG/TMAC/ARB/MIB/RFCR register macros for testmode backup, restore, and timing. Runtime register revision arrays allow common code to address mt7915 and mt7916 without hard-coding every offset in each call site.

## Risks
The highest risk is silent hardware misprogramming: a wrong base, mask, or revision offset can write valid-looking values to the wrong register. The `__REG`/`__OFFS` helpers depend on a variable named `dev`, so misuse outside expected contexts can be brittle. Several SoC/A-die values are magic hardware constants; changes require hardware documentation or vendor validation. Register definitions also encode multi-band assumptions, so band index mistakes can affect the wrong PHY.

## Test/build signals
This file is compile-tested by any mt7915 build. Useful signals are successful builds of mt7915 PCI and MT798x platform variants, runtime probe success, firmware boot, interrupt delivery, queue operation, and testmode behavior. Hardware validation should cover both mt7915/mt7916 generation differences and MT7981/MT7986 integrated paths.
