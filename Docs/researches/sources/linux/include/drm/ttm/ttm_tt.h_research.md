# Research: sources/linux/include/drm/ttm/ttm_tt.h

## Purpose
Defines the TTM translation table object that owns system pages backing non-fixed-memory buffer objects, plus population, swap/backup, mapping, and optional AGP helpers.

## Important APIs/Data Structures
`struct ttm_tt` stores page arrays, page flags, scatter-gather table, DMA addresses, swap/backup files, caching mode, and restore state. Flags include swapped, zero allocation, external, external mappable, decrypted, backed up, and private populated. APIs create/init/fini/destroy/populate/unpopulate/swapin, initialize TT managers, build kmap iterators, set up backups, and handle AGP TT binding.

## Control Flow
A BO creates a TT without pages, populates it when system backing is needed, maps or binds it for device access, may swap or back it up under pressure, and unpopulates/destroys it on teardown.

## Dependencies
Depends on pagemap/types, TTM caching/kmap iterator headers, TTM device/resource/BO declarations, file and SG types, and optional AGP-related types.

## Integration Points
Integrates system-memory backing with BO placement, TTM pools, backup storage, DMA mappings, and AGP apertures.

## Risks
External page flags disable or restrict TTM ownership. Private populated/backed-up/swapped flags are state-machine sensitive; drivers should not manipulate private flags directly except through provided helpers.

## Test/Build Signals
Build signals are TT API compatibility. Runtime signals include successful population/unpopulation, correct cache mode, swap/backup restore, and AGP bind state where applicable.
