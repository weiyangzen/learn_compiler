# Research: sources/linux/lib/crc/tests/crc_kunit.c

## Purpose
Defines KUnit correctness tests and optional benchmarks for CRC7, CRC16, CRC-T10DIF, CRC32 LE/BE, CRC32C, and CRC64 BE/NVMe.

## Important APIs/Data Structures
- Uses `struct crc_variant` to describe width, bit order, polynomial, and wrapper function.
- Global randomized test buffer is allocated with `vmalloc()` and seeded by `CRC_KUNIT_SEED`.
- Defines per-variant wrapper functions and `kunit_case` entries, with benchmark cases gated by `CONFIG_CRC_BENCHMARK`.

## Control Flow
Suite init allocates a page-rounded buffer followed by a guard page and fills it with deterministic random data. `crc_test()` runs 1000 randomized iterations per variant, comparing the implementation against `crc_ref()`, a bit-at-a-time reference implementation, across random initial CRCs, lengths, alignments, and guard-page-adjacent offsets. It also runs concurrent task/softirq/hardirq-style checks via `kunit_run_irq_test()`. Benchmark cases warm up and time fixed lengths only when benchmarking is enabled.

## Dependencies
Depends on KUnit, IRQ-context KUnit helpers, CRC public headers, prandom, vmalloc, and the CRC library variants selected in Kconfig.

## Integration Points
The CRC Kconfig can enable all covered CRC functions for this suite. The tests validate both generic and architecture-optimized dispatch because they call the public exported CRC APIs.

## Risks
Randomized tests use a fixed iteration count and seed, so they are broad but not exhaustive. Variants not listed here, such as CRC4, CRC8, CCITT, and ITU-T, are not covered by this file. Benchmarks are skipped unless explicitly enabled.

## Test/Build Signals
Primary signal is KUnit passing all enabled CRC cases. Additional signals are guard-page overread detection, interrupt-context success, and optional benchmark timing for lengths from 1 to 16384 bytes.
