# Research: sources/linux/sound/soc/codecs/wm5100-tables.c

## Purpose
This file supplies the WM5100 codec driver's regmap classification and reset-default data. It tells regmap which registers are volatile, which registers are readable, and what cached reset value should be used for each known default register. The file is hardware-table support for the wider WM5100 ASoC codec implementation rather than a standalone driver.

## Important APIs/data structures
`wm5100_volatile_register(struct device *dev, unsigned int reg)` returns whether a register should bypass normal cache assumptions because its value can change independently of cached writes. It marks reset/revision, FX control, interrupt status/raw-status registers, output status, input enable status, mic detect status, and all DSP1/DSP2/DSP3 PM/ZM/DM memory ranges as volatile.

`wm5100_readable_register(struct device *dev, unsigned int reg)` returns whether a register address is readable. It contains a large switch of explicitly readable hardware registers across control-interface, tone/PWM, clocking, ASRC/ISRC, FLL, charge-pump/LDO/mic-bias/accessory-detect, input/output, PDM, audio interfaces, mixer sources and volumes, GPIO/pad, interrupt, FX, EQ, DRC, HPF/LPF, and DSP control blocks. Its default arm also permits the DSP1/DSP2/DSP3 PM/ZM/DM memory ranges.

`wm5100_reg_defaults[WM5100_REGISTER_COUNT]` is a `struct reg_default` array initialized with register/value pairs. It seeds regmap cache defaults for reset, device revision, clocking, ASRC/ISRC, FLLs, analog bias and detect blocks, inputs, outputs, PDM speakers, AIF1/AIF2/AIF3, mixer source/volume blocks, GPIO/pads, interrupt masks/debounce, FX, four EQ blocks, DRC, HPF/LPF, and a small set of DSP control defaults.

## Control flow
The two functions are simple classifier switches. On entry they compare `reg` against known register constants from `wm5100.h`; a matching `case` returns `true`. If no explicit case matches, each function checks whether `reg` falls inside any DSP PM, ZM, or DM memory range for DSP1, DSP2, or DSP3. Range matches return `true`; all other addresses return `false`.

The defaults table has no runtime branching. It is consumed as data by the regmap setup path so the cache starts from known hardware reset values and can decide which values need to be written, restored, or skipped.

## Dependencies
The file includes `wm5100.h`, which supplies all `WM5100_*` register constants, `WM5100_REGISTER_COUNT`, and function/table declarations expected by the rest of the driver. It also relies on Linux kernel types from the included header context: `bool`, `struct device`, and `struct reg_default`. The functions' `dev` parameter is unused, which matches the regmap callback signature while keeping the classification purely address-based.

## Integration points
These symbols integrate directly with WM5100 regmap configuration. The volatile callback prevents caching of status, interrupt, mic-detect, FX, and DSP memory values that may change without normal cached writes. The readable callback prevents invalid bus reads and defines which registers user-visible controls, DAPM, debugfs, cache sync, and driver diagnostics may access. The defaults array integrates with regcache initialization and resume/cache-sync behavior, giving the wider codec driver a baseline for analog, digital audio, interrupt, mixer, and DSP control state.

## Risks
The largest risk is mismatch between the readable/volatile classifiers and the actual silicon register map. Marking a changing status register as non-volatile can leave stale cached status; marking a readable register as unreadable can break controls, debug reads, or cache sync; marking an invalid register as readable can cause bus errors or misleading diagnostics. DSP memory range endpoints must stay aligned with `wm5100.h`; an off-by-one range can expose invalid memory or hide valid firmware data. Defaults are also sensitive: wrong reset values can make resume/cache sync overwrite hardware with incorrect mixer routing, power, interrupt-mask, EQ, DRC, or clock state.

## Test/build signals
Build signals are successful compilation of this table with `wm5100.h`, including a `wm5100_reg_defaults` initializer count compatible with `WM5100_REGISTER_COUNT`. Runtime signals include successful codec probe with regmap initialization, no invalid-register warnings during cache sync or debug reads, interrupt and status registers updating live rather than from stale cache, DSP memory accesses accepted across all declared PM/ZM/DM ranges, and suspend/resume restoring defaults without audio path, clocking, or interrupt-mask regressions.
