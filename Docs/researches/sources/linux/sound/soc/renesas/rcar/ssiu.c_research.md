# Research: sources/linux/sound/soc/renesas/rcar/ssiu.c

## Purpose
`ssiu.c` implements the Serial Sound Interface Unit layer. It configures SSIU/BUSIF mode, TDM extend/split, HDMI SSI selection, BUSIF error interrupts, DMA channel requests, and compatibility mapping between older SSI-only and newer SSIU device-tree descriptions.

## Important APIs/Data Structures
- `struct rsnd_ssiu` stores the module, per-BUSIF status words, user count, logical SSI id, and BUSIF sub-id.
- `rsnd_ssiu_probe()` allocates SSIU modules, selects Gen1 or Gen2+ ops, and maps raw indexes to SSI/BUSIF ids.
- `rsnd_parse_connect_ssiu()` connects explicit SSIU nodes or compatibility BUSIF0 nodes into DAI streams.
- `rsnd_ssiu_init_gen2()` configures TDM, BUSIF ADINR/mode/DALIGN, HDMI routing, and error IRQs.
- `rsnd_ssiu_busif_err_status_clear()` reports and clears BUSIF over/under-run status.

## Control Flow
Probe uses `rcar_sound,ssiu` if present, otherwise falls back to one SSIU per SSI for compatibility. Gen2/Gen3/Gen4 id tables translate flat child indexes into `(ssi id, busif id)`. DAI parsing connects explicit playback/capture SSIU nodes, then falls back to the matching SSI BUSIF0 for DMA streams if needed. Runtime init clears BUSIF status, configures SSI mode and shared/multi synchronization, enables BUSIF error IRQs, sets Gen2+ TDM mode, programs BUSIF registers when BUSIF is used, and optionally writes HDMI selection. Start enables the BUSIF in `SSI_CTRL` and multi-SSI in `SSI_CONTROL`; stop disables them and uses a user count to avoid premature multi-SSI shutdown.

## Dependencies
SSIU depends on SSI helpers for BUSIF use, pin sharing, multi-secondary masks, and DMA mode; core stream flags for HDMI and TDM split; ADINR/DALIGN/BUSIF helpers; DMA channel request helpers; and pseudo-register mappings in `gen.c`.

## Integration Points
SSI calls `rsnd_ssiu_busif_err_status_clear()` from its IRQ handler. DMA can request channels through SSIU nodes. Core DAI parsing connects SSIU between SSI and processing modules. Debugfs dumps SSIU register windows.

## Risks
The Gen2/Gen3/Gen4 id mapping is dense and easy to break when device-tree child indexes change. BUSIF error handling only supports selected SSI ids and returns silently for others. `rsnd_ssiu_ops_gen2` is mutated to install id callbacks when explicit SSIU nodes are present, so ops are shared global state. TDM and HDMI routing assumptions are tightly coupled to SSI module ids.

## Test/Build Signals
Build should cover Gen1 and Gen2+ ops. Runtime validation should include explicit SSIU nodes, compatibility fallback from SSI nodes, Gen2/Gen3/Gen4 BUSIF id mapping, BUSIF0-7 where supported, TDM extend/split, HDMI0/HDMI1 stream flags, DMA channel requests from SSIU, and BUSIF error interrupt logging/clearing.
