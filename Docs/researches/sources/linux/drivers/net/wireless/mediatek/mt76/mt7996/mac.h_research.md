# Research: sources/linux/drivers/net/wireless/mediatek/mt76/mt7996/mac.h

## Purpose

`mac.h` is a small MT7996 MAC-facing header. It includes shared connac3 MAC definitions and declares packed DFS radar pattern data structures used by the MT7996 radar detector/firmware interface.

## Important APIs/data structures

- `#include "../mt76_connac3_mac.h"` imports common MediaTek connac3 MAC descriptor, rate, and bitfield definitions used by `mac.c` and other MT7996 files.
- `struct mt7996_dfs_pulse` describes high-level DFS pulse constraints: maximum width, power range, staggered PRI range, and constant-radar PRI range.
- `struct mt7996_dfs_pattern` is a packed firmware/hardware pattern representation with enable/stagger flags, constant-radar pulse/count/repetition bounds, staggered pulse/count/repetition bounds, PRI bounds, pulse-width bounds, reserved bytes, and staggered PRI-difference minimum.
- The include guard is `__MT7996_MAC_H`.

## Control flow

This header has no executable control flow. Its effect is compile-time: C files include it to share connac3 MAC definitions and the MT7996 DFS pattern layouts.

The `__packed` annotation on `struct mt7996_dfs_pattern` fixes the binary layout for register/firmware-facing data. Any code that serializes or copies this structure depends on field order and width matching the firmware contract.

## Dependencies

- Depends on Linux fixed-width integer aliases such as `u8`, `u32`, and `int` being available through the surrounding kernel include context.
- Depends on `../mt76_connac3_mac.h` for common MAC constants and helpers used by the MT7996 MAC implementation.
- The packed structure layout is implicitly coupled to MT7996 firmware/radar detector command formats.

## Integration points

- Included by `init.c`, `main.c`, and `mac.c` in this subset.
- Supports DFS/radar logic in `mac.c`, especially the detector setup path that transitions RDD/CAC state through MCU commands.
- Acts as the local MT7996 MAC type boundary above the shared connac3 MAC header.

## Risks

- Changing field order, type width, or packing in `struct mt7996_dfs_pattern` can break firmware ABI expectations.
- The similarly named constant-radar and staggered-radar fields are easy to confuse when constructing patterns.
- Since this header only declares structures, misuse may not be detected until firmware rejects a command or radar detection behaves incorrectly.

## Test/build signals

- A normal kernel build that compiles MT7996 MAC and DFS code is the primary build signal.
- ABI-sensitive changes should be validated with radar/CAC operation in DFS regions because the important behavior is firmware interpretation of the packed pattern.
- Static checks should confirm no unexpected padding is introduced if the structure is edited.
