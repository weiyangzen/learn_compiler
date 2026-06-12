# Research: sources/linux/sound/soc/renesas/rcar/rsnd.h

## Purpose
`rsnd.h` is the internal contract for the R-Car sound driver. It defines pseudo-register ids, module types and operations, DAI stream structures, private driver state, kcontrol helpers, generation flags, device-tree node names, and cross-file function prototypes.

## Important APIs/Data Structures
- `enum rsnd_reg` names pseudo-registers for SCU, ADG, SSIU, SSI, CTU, MIX, DVC, CMD, and related blocks.
- `enum rsnd_mod_type`, `struct rsnd_mod_ops`, and `struct rsnd_mod` define the pluggable module lifecycle.
- `struct rsnd_dai_stream` and `struct rsnd_dai` hold per-stream module links, runtime conversion state, TDM/HDMI flags, DAI format state, and constraints.
- `struct rsnd_priv` stores platform state and arrays for every probed module family.
- `struct rsnd_kctrl_cfg`, `_m`, and `_s` define mixer-control backing storage.
- Function prototypes connect core, gen, ADG, DMA, SSI, SSIU, SRC, CTU, MIX, DVC, CMD, and debugfs.

## Control Flow
The header does not execute logic, but it establishes how the implementation files compose. Core allocates `rsnd_priv`, each module probe fills its pointer/count slots, DAI parsing connects `struct rsnd_mod` pointers into `rsnd_dai_stream.mod[]`, and lifecycle callbacks are dispatched through `struct rsnd_mod_ops`. Register accesses flow through `rsnd_mod_read/write/bset` using `enum rsnd_reg` values defined here.

## Dependencies
The header includes Linux clock, device, DMA mapping, IO, list, module, OF, SH DMA, workqueue, ASoC, and PCM params headers. It is included by every local implementation file in this subset and therefore centralizes compile-time coupling.

## Integration Points
All listed source files depend on the module, DAI, register, and helper declarations in this header. Device-tree parsing uses the `RSND_NODE_*` names. Debugfs uses the conditional prototypes and fallback macro. Kcontrol users in CTU, MIX, DVC, and SRC share the kcontrol definitions and `volume_ramp_rate` export.

## Risks
Changing enum ordering or module type ordering affects register mapping tables and stream callback sequencing. The `struct rsnd_mod_ops` status semantics rely on shift/add/call macros also defined here, so adding callbacks needs matching status macros. Many helpers are macros over raw struct fields, making incorrect null assumptions easy. Generation flags combine SoC and generation bits in one `flags` field, so masks must remain consistent.

## Test/Build Signals
Build coverage is the main signal: all implementation files should compile after any header change. Runtime signals include no unsupported pseudo-register accesses, correct module names/types, valid DAI stream connections, kcontrol registration, and debugfs availability matching `CONFIG_DEBUG_FS`. ABI risk is internal to the driver, but cross-file compile failures are expected for inconsistent changes.
