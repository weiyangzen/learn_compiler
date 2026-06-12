# Research: sources/linux/sound/soc/codecs/cs35l56-sdw.c

## Purpose
`cs35l56-sdw.c` is the SoundWire binding for CS35L56/CS35L57/CS35L63 ASoC devices. It implements SoundWire-specific regmap I/O, endian conversion, late OTP reads, SoundWire properties and callbacks, interrupt work handling, attach/detach state management, PM flows, probe, and removal.

## Important APIs/Data Structures
- SoundWire register bridge constants include `CS35L56_SDW_ADDR_OFFSET`, `CS35L56_SDW_MEM_ACCESS_STATUS`, and `CS35L56_SDW_MEM_READ_DATA`.
- Regmap bus callbacks: `cs35l56_sdw_read()`, `cs35l56_sdw_write()`, and `cs35l56_sdw_gather_write()` are wrapped by `cs35l56_regmap_bus_sdw`.
- OTP reads use `cs35l56_sdw_slow_read()` with bridge status polling.
- SoundWire callbacks are collected in `cs35l56_sdw_ops`: `read_prop`, `interrupt_callback`, `update_status`, and `clk_stop`.
- PM callbacks are collected in `cs35l56_sdw_pm`.
- Device IDs include SoundWire entries for `0x3556`, `0x3557`, and `0x3563`.

## Control Flow
Probe allocates private state, records the SoundWire peripheral and link number, initializes IRQ work, selects CS35L56 or CS35L63 SoundWire regmap config, creates a custom regmap over the SoundWire bus, starts cache-only until enumeration, and calls common probe. When SoundWire reports attach, `cs35l56_sdw_init()` obtains the unique ID, optionally sets calibration index, calls `cs35l56_init()`, and unmasks codec interrupts if initialization completed. Register reads/writes offset addresses for SoundWire, split transfers at page boundaries, and swap 32-bit word byte order so higher layers see a consistent big-endian regmap. Interrupt callbacks mask/clear SoundWire interrupt state and queue power-efficient work that calls common `cs35l56_irq()`. Runtime resume handles unattach/clock-stop recovery before common resume and interrupt re-enable.

## Dependencies
This file depends on Linux SoundWire core/register APIs, regmap, PM runtime, workqueues, polling/delay helpers, byte-swap helpers, and local `cs35l56.h`. It imports namespaces `SND_SOC_CS35L56_CORE` and `SND_SOC_CS35L56_SHARED`.

## Integration Points
The SoundWire manager invokes `read_prop`, `update_status`, `interrupt_callback`, and clock-stop callbacks. Shared/core CS35L56 code supplies common probe/init/remove, IRQ handling, runtime/system PM helpers, and regmap configs. Calibration indexing uses the SoundWire UniqueId when no calibration index is preconfigured.

## Risks
Endian conversion is central: mistakes can corrupt register values or firmware control byte order. OTP registers require slow bridge reads, so status polling timeouts can fail initialization. Runtime resume may wait up to five seconds for SoundWire reinitialization after clock stop or unattach. Interrupt work uses runtime PM references; canceling instead of flushing in suspend could unbalance references, which the code explicitly avoids. Cache-only startup means register access before attach/init may be cached rather than physical.

## Test/Build Signals
Build signals include SoundWire driver registration and namespace imports. Runtime signals include attach/update debug logs, late-read failures, interrupt debug logs, initialization-complete timeout, common init/remove messages, and PM resume errors. Validation should cover page-split reads/writes, OTP slow reads, attach/unattach, clock-stop mode 1, IRQ work flushing, SoundWire interrupt mask/unmask, and all listed device IDs.
