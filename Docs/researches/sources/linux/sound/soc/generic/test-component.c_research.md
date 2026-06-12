# Research: sources/linux/sound/soc/generic/test-component.c

## Purpose
This file implements a synthetic ASoC CPU or codec component for exercising simple-card and audio-graph-card parsing. It provides configurable verbose callbacks, broad PCM capabilities, DAPM endpoints, and a timer-driven dummy PCM component path.

## Important APIs/Data Structures
`struct test_priv` stores component and DAI driver arrays plus delayed-work PCM state. `struct test_adata` selects CPU versus codec behavior and verbose component or DAI callbacks. The OF table maps compatible strings such as `test-cpu`, `test-codec`, and verbose variants to those attributes.

## Control Flow
Probe counts OF graph endpoints, allocates one DAI driver and name block per endpoint, configures component behavior as CPU or codec, installs optional verbose callbacks, and registers the component. CPU mode supplies PCM callbacks, managed buffer allocation, trigger handling, and a delayed work item that calls `snd_pcm_period_elapsed()`.

## Dependencies
The driver depends on OF graph endpoint counts, platform driver probing, ASoC component and DAI registration, delayed work, PCM hardware constraints, and generic ASoC DAPM widgets.

## Integration Points
It integrates with graph-based DTs as a fake endpoint provider. CPU variants set `legacy_dai_naming` and PCM callbacks; codec variants set `endianness` so utility code treats them as codec components for codec-to-codec checks.

## Risks
The PCM pointer uses a static counter and is not intended for production accuracy. The component intentionally logs many callbacks, which can be noisy. Probe fails if the node has no graph endpoints, so tests must model ports correctly.

## Test/Build Signals
Successful module build and component registration validate basic integration. Runtime signals are `dev_info()` milestone logs for DAI format, TDM slot, lifecycle, trigger, and component callbacks under matching test DTs.
