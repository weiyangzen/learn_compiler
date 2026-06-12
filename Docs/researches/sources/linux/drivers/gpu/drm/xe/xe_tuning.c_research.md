# Research: sources/linux/drivers/gpu/drm/xe/xe_tuning.c

## Purpose
Defines platform/engine/LRC tuning tables and processing helpers that translate matching RTP rules into register save/restore programming for Xe GTs and hardware engines.

## Important APIs/Data Structures
- Static RTP tables: `gt_tunings[]`, `engine_tunings[]`, and `lrc_tunings[]`.
- Public functions: `xe_tuning_init()`, `xe_tuning_process_gt()`, `xe_tuning_process_engine()`, `xe_tuning_process_lrc()`, and `xe_tuning_dump()`.
- Active tracking bitmaps are stored under `gt->tuning_active` for GT, engine, and LRC table entries.

## Control Flow
Initialization allocates one managed bitmap block sized for all three tuning tables and partitions it among GT, engine, and LRC active sets. Processing creates an RTP context for the GT or engine, enables active tracking for the relevant bitmap, and writes matching RTP actions into either GT register save/restore, engine register save/restore, or LRC context-image register programming. Dumping iterates the active bits and prints the matched tuning names.

## Dependencies
Depends on DRM managed allocation/printing, KUnit export visibility, Xe register definitions, GT/engine/platform types, SR-IOV helpers, and the Xe RTP rule/action framework.

## Integration Points
Called during GT and engine setup to populate register programming derived from platform rules. KUnit-visible exports let tests exercise GT and engine processing. Debug output consumes the active bitmaps to report which tunings were selected.

## Risks
Tuning table order and rule coverage matter; incorrect platform or engine-class matching can program the wrong registers. LRC tunings target context-image registers, so `xe_tuning_process_lrc()` must use the LRC register-save target. Bitmap sizing must stay in sync with table sizes.

## Test/Build Signals
Build success validates RTP macro use and register definitions. Runtime signals include active tuning dump output and KUnit coverage for exported processing functions. Error injection is enabled for `xe_tuning_init()`.
