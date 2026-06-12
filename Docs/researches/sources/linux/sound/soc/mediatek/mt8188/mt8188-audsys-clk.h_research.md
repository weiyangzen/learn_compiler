# Research: sources/linux/sound/soc/mediatek/mt8188/mt8188-audsys-clk.h

## Purpose
`mt8188-audsys-clk.h` declares the internal audsys clock registration entry point used by the MT8188 AFE clock layer.

## Important APIs and Data Structures
- `mt8188_audsys_clk_register(struct mtk_base_afe *afe)` is the only exported declaration in this header. It registers the audio-subsystem gate clocks backed by AFE register bits.
- The header relies on callers including or otherwise knowing `struct mtk_base_afe`; it does not define any structs itself.

## Control Flow
This header has no runtime flow. Its declaration is consumed by `mt8188-afe-clk.c`, whose initialization path calls the function before retrieving clock handles.

## Dependencies
The declaration depends on the MediaTek base AFE type. The implementation depends on `mt8188-audsys-clkid.h` for ids and `mt8188-reg.h` for register offsets, but those details are intentionally not exposed here.

## Integration Points
This is a narrow bridge from the higher-level AFE clock manager to the audsys gate-clock implementation. It keeps DAI files from directly registering gate clocks; they use the clock handles created by this registration instead.

## Risks
- The header does not include the base AFE declaration, so include order must provide `struct mtk_base_afe` or rely on permissive C forward declaration context from included headers.
- Because only registration is declared, any future teardown or query API would need a contract change.

## Test and Build Signals
Build errors would surface if the prototype diverges from the implementation or if include ordering stops providing `struct mtk_base_afe`. Runtime success is indirectly observed through `mt8188_afe_init_clock()` completing and DAPM clock supplies resolving.
