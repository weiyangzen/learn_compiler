# Research: sources/linux/sound/firewire/bebob/bebob_yamaha_terratec.c

## Purpose
This file provides the shared BeBoB specification for Yamaha GO44/GO46 and related TerraTec PHASE 24/X24 models.

## Important APIs/Data Structures
`clk_src_types` contains internal and S/PDIF clock classes. `clk_src_get()` reads AV/C selector function block 4. `yamaha_terratec_spec` exports the shared clock/rate spec.

## Control Flow
Clock detection reads the selector, validates that the returned index is within the two supported labels, and returns it. Sampling rate get/set delegates to the generic BeBoB stream functions.

## Dependencies
The file depends on BeBoB shared helpers and AV/C audio selector commands.

## Integration Points
The main BeBoB ID table references this spec for Yamaha and TerraTec models. Stream startup comments in `bebob_stream.c` account for Yamaha/TerraTec behavior when setting rates before establishing connections.

## Risks
The file documents high-rate noise risk when mixer tools generate many asynchronous transactions at 192 kHz. Selector values outside the two expected sources fail with `-EIO`.

## Test/Build Signals
Build requires `yamaha_terratec_spec`. Runtime signals include clock-source reads, successful generic stream discovery, and stable streaming at selected rates.
