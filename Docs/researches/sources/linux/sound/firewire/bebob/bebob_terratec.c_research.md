# Research: sources/linux/sound/firewire/bebob/bebob_terratec.c

## Purpose
This file provides the TerraTec PHASE 88 Rack FW BeBoB specification.

## Important APIs/Data Structures
`phase88_rack_clk_src_types` describes internal, S/PDIF, and word-clock sources. `phase88_rack_clk_src_get()` reads two AV/C selectors to decide the active source. `phase88_rack_spec` exports the model spec used by the probe table.

## Control Flow
Clock detection reads selector function blocks 9 and 8. If external is disabled, the clock is internal; if external is enabled and word is disabled, it reports S/PDIF; otherwise it reports word clock. Rate control uses the generic BeBoB stream get/set functions.

## Dependencies
The file depends on `bebob.h`, AV/C audio selector helpers, and generic BeBoB stream rate control.

## Integration Points
`bebob.c` selects `phase88_rack_spec` for the PHASE 88 Rack FW device ID. PCM open and proc clock output consume the clock spec through shared BeBoB helpers.

## Risks
The selector interpretation is model-specific; changing function block IDs would misreport clock source. No metering spec is provided.

## Test/Build Signals
Build requires `phase88_rack_spec` to satisfy the main probe table. Runtime signals include correct clock-source reporting in proc and valid PCM constraints from generic stream discovery.
