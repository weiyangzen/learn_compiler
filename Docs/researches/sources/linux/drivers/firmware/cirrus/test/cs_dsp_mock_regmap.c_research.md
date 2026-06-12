# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_mock_regmap.c

## Purpose
This file provides cache-only mock regmaps for `cs_dsp` KUnit tests. It simulates ADSP2 16-bit, ADSP2 32-bit, and Halo register maps without allowing real bus I/O, while giving tests tools to detect unexpected dirty register writes.

## Important APIs/Data Structures
- `cs_dsp_mock_regmap_init()` creates the appropriate regmap for the test DSP type/revision and enables cache-only mode.
- `cs_dsp_mock_regmap_drop_range()`, `cs_dsp_mock_regmap_drop_regs()`, and `cs_dsp_mock_regmap_drop_bytes()` remove expected writes from the cache.
- `cs_dsp_mock_regmap_drop_system_regs()` drops known core/system register ranges.
- `cs_dsp_mock_regmap_is_dirty()` temporarily syncs the cache to detect whether any unexpected bus write would occur.
- Exported base constants identify ADSP2 and Halo system/core bases.
- Static `regmap_config`, `regmap_range`, access table, and default arrays define the simulated maps.

## Control Flow
The mock bus read/write callbacks fail the KUnit test if regmap attempts actual bus I/O. `cs_dsp_mock_regmap_init()` chooses a config based on `priv->dsp->type` and ADSP2 revision, initializes a devm regmap with the mock bus, and sets cache-only mode so reads/writes operate on the regcache. Tests can drop known written ranges from the cache, then call `cs_dsp_mock_regmap_is_dirty()`, which disables cache-only mode, calls `regcache_sync()`, observes whether the mock write callback was reached, and returns to cache-only mode.

## Dependencies
The file depends on KUnit, regmap, Cirrus DSP/WMFW types, and the shared test utilities header. It is tightly tied to the memory maps in `cs_dsp_mock_mem_maps.c`.

## Integration Points
The exported utilities are in namespace `FW_CS_DSP_KUNIT_TEST_UTILS`. They allow the `cs_dsp` tests to run firmware loading and control operations against regmap APIs while verifying that the expected registers, and only those registers, were modified.

## Risks
Because the bus callbacks intentionally fail, any code path that requires uncached hardware access will fail tests unless the needed defaults are present in regcache. The Halo defaults include duplicated scratch address entries, which tests should account for if checking scratch behavior. Dirty-cache detection depends on dropping all expected writes first; forgetting to drop a legitimate write produces a false dirty result.

## Test/Build Signals
The file builds as part of `CONFIG_FW_CS_DSP_KUNIT_TEST_UTILS`. Good signals include successful regmap initialization for supported DSP variants, cache-only operations avoiding mock bus failures, and dirty detection catching unexpected writes after expected regions are dropped.
