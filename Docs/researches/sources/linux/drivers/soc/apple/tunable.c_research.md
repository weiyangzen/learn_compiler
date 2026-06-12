# Research: sources/linux/drivers/soc/apple/tunable.c

## Purpose
Provides helper support for Apple Silicon hardware tunables passed through device tree. Tunables are register offset/mask/value triples applied to device MMIO ranges.

## Important APIs/data structures
Exports `devm_apple_tunable_parse()` and `apple_tunable_apply()`. The public `struct apple_tunable` contains a flexible array of parsed values, each with offset, mask, and replacement bits.

## Control flow
Parse verifies the resource is at least one register, finds the named OF property, validates that its length is a multiple of three 32-bit cells, allocates a managed tunable object, decodes each triple, and checks 4-byte alignment and range. Apply iterates entries, reads the target register, clears masked bits, ORs the requested value, and writes only when changed.

## Dependencies
Depends on OF property parsing, resource sizing, managed allocation, MMIO accessors, and public `linux/soc/apple/tunable.h`.

## Integration points
Apple device drivers can parse bootloader-provided tuning properties for their own MMIO resource and apply them during probe or initialization without hard-coding board-specific values.

## Risks
Parsing validates offsets but not that `value` is contained within `mask`, so callers rely on firmware data correctness. Applying tunables is unsynchronized with other register writers.

## Test/build signals
Build requires `CONFIG_APPLE_TUNABLE`. Runtime tests should cover missing property, malformed property length, out-of-range offsets, and a known register update that changes only masked bits.
