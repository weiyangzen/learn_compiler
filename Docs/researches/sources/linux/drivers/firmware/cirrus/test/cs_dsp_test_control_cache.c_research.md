# Research: sources/linux/drivers/firmware/cirrus/test/cs_dsp_test_control_cache.c

## Purpose
This file is a KUnit test suite for `cs_dsp` control-cache behavior. It verifies how `struct cs_dsp_coeff_ctl` caches are allocated, initialized from DSP memory, read while firmware state changes, written while firmware is active or inactive, and synchronized back to registers when firmware runs again. The suite is structured to cover WMFW v1, v2, and v3/HALO control formats across multiple DSP memory layouts.

## Important APIs and Data Structures
- `struct cs_dsp_test_local`: per-test fixture state containing the mock XM header, WMFW builder, and selected WMFW version.
- `struct cs_dsp_ctl_cache_test_param`: parameter record for cache tests, carrying memory type, algorithm id, offset in DSP words, byte length, control type, and flags.
- `cs_dsp_ctl_cache_test_algs[]`: mock algorithm definitions with explicit XM/YM/ZM base addresses and sizes; these are used to compute backing register locations for each synthetic control.
- `mock_coeff_template`: base coefficient descriptor copied and adjusted per test before being encoded into mock firmware.
- `_find_alg_entry()` and `_get_alg_mem_base_words()`: local helpers that translate algorithm ids and memory types into indices and register bases used for setup.
- `_create_dummy_wmfw()`: creates a WMFW builder and injects the mandatory XM header block used by subsequent test-specific algorithm/control descriptors.
- Core `cs_dsp` APIs under test:
  - `cs_dsp_power_up()`, `cs_dsp_run()`, `cs_dsp_stop()`, `cs_dsp_power_down()`
  - `cs_dsp_coeff_lock_and_read_ctrl()`
  - `cs_dsp_coeff_lock_and_write_ctrl()`
- Mock/test utilities heavily used for setup and assertions:
  - `cs_dsp_mock_wmfw_init()`, `cs_dsp_mock_wmfw_start_alg_info_block()`, `cs_dsp_mock_wmfw_add_coeff_desc()`, `cs_dsp_mock_wmfw_end_alg_info_block()`, `cs_dsp_mock_wmfw_get_firmware()`
  - `cs_dsp_create_mock_xm_header()`
  - `cs_dsp_mock_base_addr_for_mem()`, `cs_dsp_mock_reg_addr_inc_per_unpacked_word()`
  - `cs_dsp_mock_regmap_init()`, `cs_dsp_mock_regmap_drop_bytes()`, `cs_dsp_mock_regmap_is_dirty()`, `cs_dsp_mock_xm_header_drop_from_regmap_cache()`
- DSP-side storage under observation:
  - `dsp->ctl_list` for discovered persistent control objects
  - `ctl->cache`, `ctl->len`, `ctl->offset`, `ctl->alg_region`, `ctl->fw_name`, `ctl->enabled`, `ctl->set`

## Control Flow
- Fixture setup flows through `cs_dsp_ctl_cache_test_common_init()`.
  - It allocates `struct cs_dsp_test`, creates a dummy device, initializes a mock regmap, builds a mandatory XM header, creates the WMFW builder, initializes a DSP instance with `cs_dsp_adsp2_init()` or `cs_dsp_halo_init()`, and registers cleanup actions.
  - Wrapper init functions select one of five environments: HALO WMFW v3, ADSP2 32-bit WMFW v1/v2, and ADSP2 16-bit WMFW v1/v2.
- Tests then build minimal mock firmware images by appending algorithm info blocks and coefficient descriptors to the prepared WMFW builder.
- Register-backed input data is staged directly into the mock regmap at addresses computed from algorithm base plus control offset.
- The suite divides behavior into several phases:
  - Allocation/init:
    - `cs_dsp_ctl_v2_cache_alloc()` checks that v2+ cache allocation size is at least the logical control length for a set of differently sized controls.
    - `cs_dsp_ctl_cache_init()` validates that non-volatile readable controls preload the cache from backing registers during firmware download.
    - `cs_dsp_ctl_cache_init_write_only()` validates zero-filled cache initialization for non-volatile write-only controls.
    - Multi-identity tests verify correct cache population when controls differ only by firmware name, algorithm id, memory region, or offset.
  - Reads:
    - `cs_dsp_ctl_cache_read_not_started()`, `_stopped()`, `_powered_down()`, `_stopped_powered_down()` show that readable cached controls remain accessible from cache outside the running state.
    - `_not_current_loaded_fw()` and `_not_current_running_fw()` verify that persistent controls from inactive firmware still return cached values.
    - `_read_running()` proves nonzero-flag controls read from cache while firmware runs, even if backing registers change.
    - `_read_running_zero_flags()` preserves legacy behavior: flags `0` is treated as volatile while running, so reads come from registers instead of stale cache.
  - Writes:
    - `cs_dsp_ctl_cache_writethrough()` verifies writes while running are immediately propagated to registers.
    - `_writethrough_unchanged()` and `_write_unchanged_not_started()` verify the return value convention where unchanged writes return `0`.
    - `_write_not_started()`, `_write_stopped()`, `_write_powered_down()`, `_write_stopped_powered_down()`, `_write_not_current_loaded_fw()`, `_write_not_current_running_fw()` all confirm that writes outside the active-running context only mutate cache and do not dirty backing registers.
  - Synchronization/reapply:
    - `_sync_write_before_run()`, `_sync_write_after_stop()`, and `_sync_write_not_current_fw()` verify deferred cache writes are flushed to registers on the next relevant `cs_dsp_run()`.
    - `_sync_write_while_running()` verifies a value written while running remains authoritative across stop/restart cycles.
    - `_sync_reapply_every_run()`, `_sync_reapply_after_fw_reload()`, and `_sync_reapply_after_fw_swap()` prove cached values persist and are re-applied after repeated runs, same-firmware reloads, and firmware swaps.
- Parameterized coverage is built with `KUNIT_ARRAY_PARAM()` over length, offset, memory region, algorithm id, readable/writeable flag combinations, and write-only lengths.
- Suite registration at the end binds different test-case arrays to WMFW-version-specific KUnit suites, excluding ZM and zero-flag-running cases where the underlying format does not support them.

## Dependencies
- KUnit infrastructure: `<kunit/device.h>`, `<kunit/resource.h>`, `<kunit/test.h>`
- Cirrus DSP interfaces and mocks:
  - `<linux/firmware/cirrus/cs_dsp.h>`
  - `<linux/firmware/cirrus/cs_dsp_test_utils.h>`
  - `<linux/firmware/cirrus/wmfw.h>`
- Kernel helpers:
  - `<linux/list.h>` for control-list inspection
  - `<linux/random.h>` for randomized buffer contents
  - `<linux/regmap.h>` for raw register reads/writes
  - `<linux/build_bug.h>` for compile-time assertions
- The suite assumes the cs_dsp mock utilities can emulate different DSP memory maps and preserve regmap/cache state transitions faithfully.

## Integration Points
- Integrates directly with the `cs_dsp` firmware-loading lifecycle:
  - firmware download via `cs_dsp_power_up()`
  - runtime enable/disable via `cs_dsp_run()` and `cs_dsp_stop()`
  - DSP shutdown via `cs_dsp_power_down()`
- Exercises persistent control objects in `dsp->ctl_list`, so it implicitly validates how control discovery and identity interact with later cache operations.
- Depends on WMFW parsing to create controls before cache tests can proceed; this makes it a downstream consumer of the logic covered more directly in `cs_dsp_test_control_parse.c`.
- Tests both ADSP2 and HALO initialization paths, so regressions in architecture-specific region descriptions or base-address handling will surface here.

## Risks
- The file is large and highly stateful; many tests share the same setup pattern but differ only in state transitions, so subtle semantic drift in helper behavior could invalidate multiple expectations at once.
- Several tests assume the mock regmap accurately models dirty-cache behavior and raw register visibility. If the mock diverges from real hardware semantics, cache correctness could be overstated.
- Backward-compatibility behavior for `flags == 0` is explicitly preserved only in specific running-state tests; this is a known compatibility corner that could regress if control semantics are simplified.
- Multi-firmware and reapply tests depend on persistent `ctl_list` objects surviving reloads and swaps. Changes to control lifetime or deduplication rules could break these tests in non-obvious ways.
- ZM-related coverage is conditional on `cs_dsp_mock_has_zm(priv)`, so some environments may miss that dimension entirely.

## Test and Build Signals
- Registered as five slow KUnit suites:
  - `cs_dsp_ctl_cache_wmfwV3_halo`
  - `cs_dsp_ctl_cache_wmfwV1_adsp2_32bit`
  - `cs_dsp_ctl_cache_wmfwV2_adsp2_32bit`
  - `cs_dsp_ctl_cache_wmfwV1_adsp2_16bit`
  - `cs_dsp_ctl_cache_wmfwV2_adsp2_16bit`
- Coverage breadth is strong:
  - initialization for readable and write-only controls
  - multiple firmware/algorithm/memory/offset identity cases
  - reads in every lifecycle state
  - writes in running and non-running states
  - deferred synchronization and reapplication after restart/reload/swap
- Version-specific suite arrays encode format differences:
  - v1 excludes multi-offset tests because one control per algorithm-memory tuple is supported
  - v2 adds allocation and multi-offset coverage
  - v3/HALO omits ZM and zero-flags-running matrices consistent with that environment
- The file itself contains only tests, so build signal comes from successful KUnit compilation and execution rather than exported runtime code paths.
