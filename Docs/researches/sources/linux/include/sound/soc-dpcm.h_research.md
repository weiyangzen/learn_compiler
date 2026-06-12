# Research: sources/linux/include/sound/soc-dpcm.h

## Purpose
This header defines ASoC Dynamic PCM support, which connects frontend PCM streams to backend DAI links at runtime based on routing and DAPM path state.

## Important APIs and Data Structures
Enums describe runtime update origin (`snd_soc_dpcm_update`), FE-BE link lifecycle (`snd_soc_dpcm_link_state`), PCM stream state (`snd_soc_dpcm_state`), and trigger ordering (`snd_soc_dpcm_trigger`). `struct snd_soc_dpcm` links a frontend runtime and backend runtime with list entries and optional debugfs state. `struct snd_soc_dpcm_runtime` stores FE/BE client lists, user count, hardware params, update state, PCM state, pending trigger, BE start/pause refcounts, and FE pause tracking. Macros iterate FE and BE client lists, including safe and rollback traversal. APIs cover substream lookup, runtime route updates, path collection, backend startup/stop/disconnect/hw_params/hw_free/prepare/trigger, DAPM stream events, and path-walk helpers.

## Control Flow
When FE streams open or route controls change, DPCM updates compute connected backend paths through DAPM. Backend DAIs are started, configured, prepared, triggered, stopped, and disconnected as FE state changes. Rollback helpers unwind backend startup in reverse order when partial setup fails.

## Dependencies
The header depends on lists, slab allocation, ALSA PCM parameters, ASoC PCM runtimes, DAPM widget lists, cards, and optional debugfs. It is included by the ASoC core header and interacts heavily with DAPM.

## Integration Points
DPCM connects dynamic frontend links, backend links marked `no_pcm`, DAPM routes, and PCM trigger sequencing. Machine drivers influence behavior through DAI link trigger settings and merged format/channel/rate flags from `soc.h`.

## Risks
FE/BE state machines must remain synchronized; stale links or incorrect rollback can leave a backend started or configured after frontend failure. `trigger_pending`, `be_start`, and `be_pause` fields require correct stream locking in implementation code. Path walking must stop at backend widgets at the right time or it can connect unintended routes.

## Test and Build Signals
Build signals include dynamic PCM and DAPM users compiling with and without debugfs. Runtime signals include correct FE-to-BE route updates, backend startup/hw_params/trigger only for active routes, clean rollback on errors, accurate pause/resume behavior, and debugfs state matching runtime links.
