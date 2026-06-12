# Research: sources/linux/drivers/net/ethernet/marvell/octeontx2/af/rvu_reg.c

## Purpose

`rvu_reg.c` validates whether a requested hardware register offset is legal for a specific RVU register map. In this subset it supports the NIX transmit scheduler queue hardware register map and rejects unsupported maps, blocks, unaligned offsets, and offsets outside allowlisted ranges.

## Important APIs and Data Structures

- `struct reg_range` stores an inclusive start and exclusive end offset.
- `struct hw_reg_map` stores a register block identifier, number of valid ranges, a mask applied to requested offsets, and up to `MAX_REG_RANGES` valid ranges.
- `txsch_reg_map[NIX_TXSCH_LVL_CNT]` defines valid register ranges for SMQ, TL4, TL3, TL2, and TL1 transmit scheduler levels.
- `rvu_check_valid_reg(int regmap, int regblk, u64 reg)` is the sole public function. It returns `true` only for 64-bit-aligned offsets in supported ranges.

## Control Flow

`rvu_check_valid_reg()` first rejects offsets that are not 8-byte aligned. It then accepts only `TXSCHQ_HWREGMAP`; for that map it validates `regblk` against `NIX_TXSCH_LVL_CNT` and selects the corresponding entry in `txsch_reg_map`. It checks that the selected map's `regblk` matches the requested block, masks the register offset with `map->mask`, and linearly scans the configured ranges. A range match returns `true`; otherwise it returns `false`.

## Dependencies

The file includes Linux module and PCI headers plus `rvu_struct.h`, `common.h`, `mbox.h`, and `rvu.h` for register-map identifiers and NIX scheduler constants. It does not perform hardware access itself; it only validates offsets.

## Integration Points

- Mailbox or debug/register access paths can call `rvu_check_valid_reg()` before allowing PF/VF or administrative reads/writes into scheduler register windows.
- The function provides a small security boundary by ensuring only known scheduler ranges are reachable through the supported register map.

## Risks

- The range end values are exclusive. Misreading them as inclusive would omit the last register or allow an extra one in future edits.
- `reg &= map->mask` can intentionally fold high bits out of an address. If future maps need wider offsets or different address interpretation, the mask must be reviewed.
- Only TX scheduler maps are supported. New callers expecting validation for other maps will receive `false` until this file is extended.
- The static table must stay synchronized with hardware register definitions for each scheduler level.

## Test and Build Signals

- Unit-level checks can exercise unaligned offsets, unsupported `regmap`, out-of-range `regblk`, each valid range boundary, and just-before/just-after offsets.
- Build signals are minimal; most errors would be missing constants or table initializer mismatches if NIX scheduler level definitions change.
