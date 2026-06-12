# Research: sources/linux/drivers/input/keyboard/mtk-pmic-keys.c

## Purpose
MediaTek PMIC power/home key driver for several MT63xx PMICs. It reports PMIC status bits as key events and configures optional long-press reset behavior.

## Important APIs and Data Structures
Per-chip `struct mtk_pmic_regs` tables define key debounce/status registers, interrupt select masks, reset register, long-press mask, and whether separate release IRQs exist. `struct mtk_pmic_keys` owns input, device, regmap, and two `mtk_pmic_keys_info` entries for power/home keys.

## Control Flow
Probe selects chip data by OF compatible, gets the parent MT6397 regmap, allocates input, counts child key nodes, and for each child obtains named IRQs, reads `linux,keycodes`, notes wakeup, programs interrupt select bits, requests press and optional release threaded IRQs, and sets key capability. After input registration, long-press reset setup reads `power-off-time-sec` and `mediatek,long-press-mode` and updates PMIC reset bits. IRQ threads read the key debounce/status register, invert the masked value into pressed state, report key, and sync. Suspend/resume toggles wake IRQs for configured wakeup keys.

## Dependencies
Depends on MT6397/MT63xx MFD register headers, parent regmap, OF child nodes, platform named IRQs, input core, and PM sleep ops.

## Integration Points
Platform driver `mtk-pmic-keys`; compatible strings cover mt6397, mt6323, mt6331, mt6357, mt6358, and mt6359 key blocks.

## Risks
Child node order is assumed to match powerkey then homekey register/IRQ arrays. Some chip table masks are subtle and one mt6357 home reset mask uses an index-looking value. Invalid long-press mode silently falls through without error.

## Test and Build Signals
Validate per-compatible register table selection, named IRQ lookup, press/release IRQ variants, child keycode parsing, wakeup suspend/resume, and reset-bit programming.
