# Research: sources/linux/sound/aoa/core/core.c

## Purpose
Implements the central AOA registry that connects one fabric with registered codec drivers and manages codec/fabric lifetime.

## Important APIs/Data Structures
Exports `aoa_codec_register()`, `aoa_codec_unregister()`, `aoa_fabric_register()`, `aoa_fabric_unregister()`, and `aoa_fabric_unlink_codec()`.

## Control Flow
Codecs may register before or after the fabric. When a fabric is present, codecs are offered via `found_codec()`, then initialized and notified through `attached_codec()`. Fabric registration initializes the ALSA card and attaches unassigned codecs; unregister unlinks codecs and cleans up ALSA.

## Dependencies
Depends on AOA public types, Linux modules/list APIs, and local ALSA helpers.

## Integration Points
Used by all AOA codec modules and the layout fabric. It enforces the single-fabric model and exports symbols to sibling modules.

## Risks
Module reference counts must balance across attach, init failure, unlink, codec unregister, and fabric unregister. The global fabric and codec list imply no multi-fabric or multi-card concurrency model.

## Test/Build Signals
Runtime signals include codec attach/detach logs, ALSA card initialization, and clean module unload without leaked references.
