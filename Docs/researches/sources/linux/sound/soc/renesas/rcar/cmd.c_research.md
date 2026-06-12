# Research: sources/linux/sound/soc/renesas/rcar/cmd.c

## Purpose
`cmd.c` implements the SCU CMD routing block used when CTU, MIX, or DVC modules are present. It selects SRC-to-CTU/MIX/DVC paths, configures CMD BUSIF formatting, and starts/stops CMD transfer.

## Important APIs/Data Structures
- `struct rsnd_cmd` wraps a single `struct rsnd_mod`.
- `rsnd_cmd_probe()` creates one CMD module per DVC instance.
- `rsnd_cmd_attach()` connects a CMD module into a DAI stream.
- `rsnd_cmd_init()` computes route bits and writes `CMD_ROUTE_SLCT`, `CMD_BUSIF_MODE`, `CMD_BUSIF_DALIGN`, and CMD timing.
- `rsnd_cmd_ops` supplies `.init`, `.start`, `.stop`, `.get_status`, and optional debugfs callbacks.

## Control Flow
During probe, the driver allocates `priv->cmd` only if DVC modules exist, using the DVC count as the CMD count. CTU, MIX, and DVC probe callbacks attach a CMD with the same raw id. On stream initialization, CMD is skipped if neither MIX nor DVC is in the stream. MIX mode scans all DAIs to OR together route bits for SRCs feeding the same MIX. DVC-only mode picks a route and command case from the current SRC id. CMD then configures BUSIF mode/alignment, asks ADG for CMD timing, and later writes `CMD_CTRL` on start/stop.

## Dependencies
CMD depends on SRC, CTU, MIX, DVC, ADG, the shared DAI iteration helpers, and core helpers for BUSIF shift and data alignment. It assumes the SoC register mappings for CMD live in the SCU pseudo-register window.

## Integration Points
CTU, MIX, and DVC each call `rsnd_cmd_attach()` from their `.probe` callback, so CMD becomes part of the stream before runtime callbacks. ADG supplies `CMDOUT_TIMSEL`. Debugfs can dump the CMD register block from SCU space.

## Risks
The path tables only cover selected SRC ids, and out-of-range or unexpected topology returns errors or can index sparse static tables. MIX routing deliberately trusts integrator-provided data paths and does not reject impossible SRC combinations. CMD count following DVC count means CTU/MIX topologies without DVC do not get CMD modules through this probe path.

## Test/Build Signals
Build should verify sparse array initializers and SCU register enums resolve. Runtime validation should cover DVC-only and MIX paths, multiple DAIs feeding one MIX, bad SRC ids, and start/stop register writes. Debugfs dumps should show route, BUSIF mode/alignment, timing, and control registers changing as streams start.
