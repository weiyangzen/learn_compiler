# Research: sources/linux/drivers/clk/mediatek/clk-mt8183-audio.c

## Purpose
Provides subsystem-local gate clocks for the block described by MediaTek MT8183 audio clocks driver. The file is table-driven: register layouts and gate descriptors are declared statically and then handed to the generic MediaTek clock probe path.

## Important APIs/Data Structures
- `mtk_gate` tables: `audio_clks`.
- Clock descriptors: `audio_desc`.
- Registration entry points: probe `clk_mt8183_audio_probe()`, remove `clk_mt8183_audio_remove()`.
- DT match table: `of_match_clk_mt8183_audio` for `mediatek,mt8183-audiosys`.

## Control Flow
- `clk_mt8183_audio_probe()` first uses `mtk_clk_simple_probe()` to register the local gate descriptor and then calls `devm_of_platform_populate()` so child audio subdevices under the same node can appear after clocks are available.
- `clk_mt8183_audio_remove()` has to depopulate those child devices before delegating to `mtk_clk_simple_remove()`, so the file coordinates more than pure clock registration.

## Dependencies
- Local MediaTek clock helpers used here: `clk-mtk.h`, `clk-gate.h`.
- Clock IDs and reset IDs come from `dt-bindings/clock/mt8183-clk.h`.
- Kernel framework dependencies visible in this file include platform-device registration, child platform population.

## Integration Points
- Device-tree nodes matched by `mediatek,mt8183-audiosys` obtain their provider data from `audio_desc`. Consumers in the same SoC clock tree then resolve clock IDs through the common clock framework against this provider.
- Probe also enables subordinate platform devices after clocks are registered, so clock availability is part of a wider subsystem bring-up contract.
- The post-probe `devm_of_platform_populate()` call means this driver is also the enablement point for child audio platform devices under the same DT node.

## Risks
- This is a gate-focused driver, so the main risks are wrong status bit mappings, incorrect parent names, or exposing a gate that firmware expects to remain running.
- Because probe also populates child devices, a clock-registration regression can cascade into missing audio subdevices rather than only missing clock lookups.

## Test/Build Signals
- Build signal is straightforward: the file must compile with the referenced MediaTek clock helper APIs, the DT-binding clock IDs, and any reset or FHCTL helpers it names.
- Runtime bring-up signal is successful probing of `mediatek,mt8183-audiosys` and visible clock-provider registration through the common helper path.
- A practical validation signal is that downstream MediaTek subsystem drivers can resolve the exported clock IDs without `-EPROBE_DEFER` loops or missing-clock warnings.
- For the audio file, another useful signal is that child platform devices appear only after the clock provider has been installed.
