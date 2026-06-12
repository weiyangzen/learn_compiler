# Research: sources/linux/drivers/base/regmap/regmap-kunit.c

## Purpose

This file is the main unit-test suite for regmap core behavior. It uses RAM-backed mock buses to exercise caching, defaults, raw access, stride enforcement, register windows, cache invalidation, bypass mode, patching, and synchronization logic across multiple cache implementations and endian modes.

## Important APIs and Data Structures

- Test-private state:
  - `struct regmap_test_priv`
  - `struct regmap_test_param`
- Parameter generators:
  - `regcache_types`
  - `real_cache_types_only`
  - `flat_cache_types`
  - `real_cache_types`
  - `sparse_cache_types`
  - `raw_test_types`
  - `raw_test_cache_types`
- Mock-map constructors:
  - `gen_regmap()` for `regmap_init_ram()`
  - `gen_raw_regmap()` for `regmap_init_raw_ram()`
- Helper callbacks:
  - `reg_default_test_cb()`
  - `reg_5_false()`
  - `reg_zero()`
  - `ram_reg_zero()`
- KUnit suite entry points:
  - `regmap_test_init()`
  - `regmap_test_exit()`
  - `regmap_test_suite`

## Control Flow

Each test case receives a parameterized cache/endian/offset configuration through KUnit’s array parameter support. `regmap_test_init()` allocates a dummy device and stores the `struct kunit *` on it so helper callbacks can inspect per-test state.

`gen_regmap()` and `gen_raw_regmap()` build randomized backing storage, optionally synthesize register defaults, and create RAM-backed regmaps using the test-specific cache and endian configuration. Successful maps are registered with a KUnit cleanup action that calls `regmap_exit()`.

The individual tests then cover several behavioral clusters:

- Basic functional I/O:
  - single read/write
  - bulk read/write
  - multi-register read/write
- Access-policy enforcement:
  - read-bypassed access
  - volatile access behavior in cache-only mode
  - readonly/writeonly register handling
  - stride enforcement
- Default-value handling:
  - static defaults
  - raw defaults read from hardware
  - dynamic `reg_default_cb` population for flat caches
- Register windows and ranges:
  - selector/window remapping
  - cache sync interactions with window registers
- Cache-state transitions:
  - bypass mode
  - cache-only mode
  - mark-dirty plus sync
  - default suppression during sync
  - patch handling
  - region dropping
  - sparse/non-contiguous cache blocks
  - cache presence tracking
- Raw access semantics:
  - endian-correct raw reads and writes
  - no-increment raw writes
  - cache-only raw writes followed by sync

The suite definition at the bottom enumerates all test functions against the relevant parameter set, which multiplies the coverage across `REGCACHE_NONE`, `REGCACHE_FLAT`, `REGCACHE_FLAT_S`, `REGCACHE_RBTREE`, and `REGCACHE_MAPLE`, with extra variants for fast I/O, register offsets, and raw endianness.

## Dependencies

- KUnit core (`kunit/test.h`, device and resource helpers).
- Internal regmap test helpers from `internal.h`.
- RAM-backed regmap transport shims in `regmap-ram.c` and `regmap-raw-ram.c`.
- Generic regmap public APIs including cache control, raw I/O, patching, and range/window support.

## Integration Points

- Provides regression coverage for the regmap core rather than any one transport backend.
- Uses the testing-only RAM transports as controllable fake hardware.
- Encodes expectations that other regmap backends inherit, such as cache-bypass semantics, raw-endian handling, and selector-window behavior.

## Risks

- Transport-specific backends like I2C, SPI, MMIO, SPMI, and IRQ handling are not directly exercised here; this is strong core coverage, not full integration coverage.
- The raw-regmap tests disable locking for some cache types, which matches implementation constraints but means they do not model all real-world locking combinations.
- Several behaviors are parameter-sensitive, so adding a new cache backend or changing default formatting rules can break many cases at once.

## Test and Build Signals

- This file is itself the strongest build/test signal in the regmap directory.
- It registers a KUnit suite named `regmap`.
- Coverage spans cache backends, fast-I/O mode, sparse caches, raw endian variants, and register-window behavior, making it the primary regression net for regmap core changes.
