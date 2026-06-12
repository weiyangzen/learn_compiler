# Research: sources/linux/sound/soc/renesas/rcar/debugfs.c

## Purpose
`debugfs.c` exposes per-DAI playback/capture debugfs files for inspecting ADG clock state, module status, and module register windows when `CONFIG_DEBUG_FS` is enabled.

## Important APIs/Data Structures
- `rsnd_debugfs_show()` is the seq_file show callback used by generated playback/capture files.
- `rsnd_debugfs_reg_show()` prints raw MMIO register blocks.
- `rsnd_debugfs_mod_reg_show()` maps module register ids to physical/base addresses via `gen.c`.
- `rsnd_debugfs_probe()` creates `rdaiN/playback` and `rdaiN/capture` files under the ASoC component debugfs root.

## Control Flow
Component probe calls `rsnd_debugfs_probe()`. For Gen2 and later, it creates one directory per RDAI and two read-only files backed by the corresponding `rsnd_dai_stream`. Reading a file prints ADG clock information, iterates connected modules, prints module name and status, and delegates module-specific register dumps through each module's `.debug_info` callback.

## Dependencies
The file depends on `CONFIG_DEBUG_FS`, Linux debugfs/seq_file APIs, core DAI/module iteration helpers, ADG debug output, and `gen.c` physical/base address helpers. Gen1 is explicitly skipped.

## Integration Points
The component driver in `core.c` uses `rsnd_debugfs_probe` as its `.probe` callback. Module files such as SSI, SSIU, SRC, CTU, MIX, DVC, CMD, and DMA-PP optionally provide `.debug_info` callbacks consumed here.

## Risks
`rsnd_debugfs_show()` assumes an SSI module exists and derives `priv` from it; malformed or ADG-only streams would not be safe to dump. Raw register reads can expose stale or transient hardware state. The files are auto-cleaned by ASoC debugfs cleanup, so no local remove path exists.

## Test/Build Signals
Build with and without `CONFIG_DEBUG_FS` should compile, with the non-debug path using the header macro fallback. Runtime signals include `/sys/kernel/debug/asoc/.../rdaiN/playback` and `capture` files, readable ADG clock summaries, per-module status words, and correct register dumps for connected modules.
