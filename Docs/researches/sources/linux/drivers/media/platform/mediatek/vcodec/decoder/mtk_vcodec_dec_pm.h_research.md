# Research: sources/linux/drivers/media/platform/mediatek/vcodec/decoder/mtk_vcodec_dec_pm.h

## Purpose
`mtk_vcodec_dec_pm.h` declares the decoder PM/clock initialization and hardware enable/disable APIs.

## Important APIs/Data Structures
- `mtk_vcodec_init_dec_clk()` initializes decoder clock state for a platform device.
- `mtk_vcodec_dec_enable_hardware()` powers, clocks, locks, and enables IRQs for a decoder hardware index.
- `mtk_vcodec_dec_disable_hardware()` records state, disables IRQs, powers/clocks off, and unlocks the hardware index.

## Control Flow
Probe code initializes clocks first. Decode workers call enable before programming hardware and disable after completion/error handling.

## Dependencies
It includes the decoder driver header for `struct mtk_vcodec_pm` and `struct mtk_vcodec_dec_ctx`.

## Integration Points
The main platform driver, child hardware driver, and codec implementation files use this header to coordinate hardware access.

## Risks
The API does not enforce pairing at compile time; caller error can leave mutexes locked or hardware powered. The hardware index must match the platform architecture and subdevice bitmap.

## Test/Build Signals
Build validates PM helper declarations across parent, child, and codec implementation objects. Runtime validation is balanced hardware enable/disable around decode operations.
