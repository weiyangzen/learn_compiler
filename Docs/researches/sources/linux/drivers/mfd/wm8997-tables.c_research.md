# Research: sources/linux/drivers/mfd/wm8997-tables.c

## Purpose
This file provides data tables and exported support objects for the Arizona-family WM8997 codec. It supplies silicon revision patches, always-on and main IRQ chip descriptions, register defaults, readable/volatile register predicates, and the I2C regmap configuration used by the wider Arizona MFD core.

## Important APIs/Data Structures
- `wm8997_reva_patch[]` is applied only for revision A silicon through `wm8997_patch()`.
- `wm8997_aod_irqs[]` and exported `wm8997_aod` describe the always-on interrupt block for selected GPIO and jack-detect events.
- `wm8997_irqs[]` and exported `wm8997_irq` describe the main five-register interrupt block.
- `wm8997_reg_default[]` contains cached reset/default values for the regmap.
- `wm8997_readable_register()` enumerates the valid WM8997 register space, including clocks, FLLs, mic/headphone detect, input/output paths, AIF/SLIMbus controls, mixers, GPIO, IRQ, EQ, DRC, filters, and sample-rate conversion registers.
- `wm8997_volatile_register()` marks reset, revision, status, interrupt, AOD, and selected live control/status registers as volatile.
- Exported `wm8997_i2c_regmap` uses 32-bit big-endian register addresses, 16-bit big-endian values, `REGCACHE_MAPLE`, max register `0x31ff`, defaults, and access predicates.

## Control Flow
The file has no driver registration of its own. The Arizona core calls `wm8997_patch()` during chip setup; revision `0` registers the patch table, and later revisions skip it. The core also consumes `wm8997_aod`, `wm8997_irq`, and `wm8997_i2c_regmap` when constructing interrupt domains and the regmap. During normal operation, regmap invokes the readable and volatile callbacks whenever it validates or caches register accesses.

## Dependencies
- Arizona MFD core and register headers provide `struct arizona`, IRQ indices, register addresses, and bit masks.
- Linux regmap and module infrastructure provide patch registration, IRQ-chip descriptors, defaults, and exports.
- Local `"arizona.h"` connects these tables to the rest of the Arizona driver family.

## Integration Points
- The parent Arizona MFD driver selects this table set for WM8997 devices.
- Child drivers for codec, extcon/jack detect, GPIO, haptics, and related blocks rely on the register address whitelist and volatile status handling.
- AOD IRQ support integrates with wake-capable jack/GPIO events separate from the main interrupt block.

## Risks
- The readable-register switch is the authoritative whitelist; missing an address can break a feature even if the register exists in hardware.
- Volatile-register omissions can cache live interrupt/status values and cause stale behavior after PM transitions or event handling.
- Revision patching is conditional on `arizona->rev`; incorrect revision reporting can skip required fixes or apply them to the wrong silicon.
- The file is mostly generated-looking tables, so semantic review should focus on exported object names, register ranges, and variant differences rather than formatting.

## Test/Build Signals
- Build signals include successful export of `wm8997_patch`, `wm8997_aod`, `wm8997_irq`, and `wm8997_i2c_regmap`.
- Probe should create a 32-bit-address regmap with Maple cache and should apply the revision-A patch only on revision 0.
- Runtime validation should exercise main IRQs, AOD wake IRQs, jack/microphone detect status, audio path register access, and suspend/resume cache behavior.
