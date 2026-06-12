# Research: sources/linux/include/uapi/sound/snd_ar_tokens.h

## Purpose
This header defines Qualcomm AudioReach topology tokens for ALSA ASoC topology data, covering subgraphs, containers, modules, links, hardware interface settings, and logging.

## Important APIs/Data Structures
Important constants describe subgraph performance mode, direction, scenario, container capability, graph position, processor domain, PCM interleaving, and I2S word-select source. Token IDs are grouped as DAI, subgraph, container, module connection, module hardware-format, and logging tokens. `audioreach_module_priv_data` wraps module private config data.

## Control Flow
Topology loading parses numeric tokens into AudioReach graph objects, then the driver sends equivalent APM graph/container/module configuration to firmware.

## Dependencies
It includes `<linux/types.h>` and uses little-endian UAPI fields in `audioreach_module_priv_data`.

## Integration Points
It integrates with Qualcomm ASoC topology parsers, AudioReach firmware graph setup, and kcontrols such as graph mix and volume controls.

## Risks
Several tokens encode port fanout by repeated numbered fields, increasing parser boundary risk. Deprecated port-count tokens must remain accepted for old topology files.

## Test/Build Signals
Build signals come from Qualcomm ASoC topology parser compilation. Runtime signals include successful graph open/start, valid module links, and firmware acceptance of module config type `SND_SOC_AR_TPLG_MODULE_CFG_TYPE`.
