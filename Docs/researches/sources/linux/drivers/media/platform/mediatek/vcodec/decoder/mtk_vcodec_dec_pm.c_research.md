# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_pm.c

## Purpose
`mtk_vcodec_dec_pm.c` manages decoder clocks, runtime power, IRQ enablement, child-device power sequencing, and inner-racing register preservation for MediaTek decoder hardware.

## Important APIs/Data Structures
- `mtk_vcodec_init_dec_clk()` discovers clock names from device tree and obtains clock handles.
- Internal power/clock helpers wrap runtime PM and `clk_prepare_enable()`/`clk_disable_unprepare()`.
- IRQ helpers enable/disable parent or subdevice IRQs by hardware index.
- `mtk_vcodec_load_racing_info()` and `mtk_vcodec_record_racing_info()` restore/save 132 misc-register words for inner-racing capability.
- `mtk_vcodec_dec_enable_hardware()` and `mtk_vcodec_dec_disable_hardware()` are exported hardware enter/exit functions.

## Control Flow
Decode code calls enable before touching hardware. The function locks the per-hardware mutex, powers/clocks LAT dependencies when needed, powers/clocks the selected hardware, enables IRQs, and restores racing info if supported. Disable records racing info, disables IRQs, turns clocks/power off in reverse, handles LAT dependency shutdown, and unlocks the mutex.

## Dependencies
It depends on clocks, IRQ APIs, OF clock names, runtime PM, decoder hardware structures, and common subdevice/current-context utilities.

## Integration Points
Stateful/stateless codec implementations call exported enable/disable helpers around hardware operations. Parent and child decoder drivers both use `mtk_vcodec_init_dec_clk()` for clock discovery.

## Risks
Enable/disable must be balanced or per-hardware mutexes and runtime PM references leak. LAT/core architectures power LAT0 when enabling core, so dependency sequencing is hardware-sensitive. Inner-racing register offsets are hard-coded from `VDEC_MISC + 0x100`.

## Test/Build Signals
Runtime signals include clocks enabling without rollback errors, IRQs firing only while hardware is enabled, runtime PM reference balance, and correct decode behavior on inner-racing-capable platforms.
