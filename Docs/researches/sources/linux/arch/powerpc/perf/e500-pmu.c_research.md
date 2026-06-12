# Research: sources/linux/arch/powerpc/perf/e500-pmu.c

## Purpose
Defines the Freescale e500-family PMU description used by the shared embedded perf runtime. Its main job is to translate generic/cache/raw event requests into e500 hardware event encodings and register the PMU for matching processor versions.

## Important APIs/data structures
- `e500_generic_events[]`: maps generic perf hardware events to e500 event numbers.
- `e500_cache_events[][][]`: maps perf cache triplets to e500 event codes, `0` for unsupported and `-1` for nonsensical combinations.
- `e500_xlate_event()`: validates raw event IDs, marks threshold-capable/restricted events, and rejects illegal threshold usage.
- `struct fsl_emb_pmu e500_pmu`: declares PMU name, counter counts, restricted-counter count, translation hook, and event tables.
- `init_e500_pmu()`: matches PVR values and registers the PMU.

## Control flow
- Boot-time init reads PVR to distinguish classic e500, e500mc, and e5500 variants.
- It adjusts `num_events` for wider event spaces on newer variants and rejects unsupported CPUs.
- On a supported CPU it calls `register_fsl_emb_pmu(&e500_pmu)`, after which `core-fsl-emb.c` handles all runtime perf operations.
- During runtime event creation, `core-fsl-emb.c` uses the tables and `e500_xlate_event()` here to translate user requests.

## Dependencies
- Depends on `struct fsl_emb_pmu` and flag definitions such as `FSL_EMB_EVENT_VALID`, `FSL_EMB_EVENT_RESTRICTED`, and threshold bits.
- Uses PVR version macros from `asm/cputable.h`.
- Runtime behavior is delegated to `core-fsl-emb.c`.

## Integration points
- Registers the e500-family PMU with the shared Freescale embedded perf core.
- Supplies the generic/cache/raw translation contract consumed by `fsl_emb_pmu_event_init()`.
- Its restricted-event policy directly affects counter allocation logic in `core-fsl-emb.c`.

## Risks
- Raw-event translation is table-driven and architecture-specific; incorrect event IDs silently produce wrong measurements.
- Threshold events are only valid for a small event-number range, so mistakes in that range or mask handling would reject valid requests or accept invalid ones.
- CPU matching is PVR-based; missing a derivative means no PMU support at boot.

## Test/build signals
- Registered via `early_initcall(init_e500_pmu)`, so support is chosen during architecture bring-up.
- Thin descriptor structure implies most runtime coverage comes through the shared embedded PMU core and platform perf tests.
