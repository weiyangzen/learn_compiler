# Research: sources/linux/drivers/base/regmap/regmap-mmio.c

## Purpose

This file implements regmap over memory-mapped I/O or I/O-port style access. It selects width-specific read/write functions, handles little- versus big-endian register views, supports no-increment FIFO-style transfers, and can gate accesses with an optional clock.

## Important APIs and Data Structures

- `struct regmap_mmio_context`: stores register base, value width, endian mode, optional clock, and the chosen read/write function pointers.
- Validation and setup helpers:
  - `regmap_mmio_regbits_check()`
  - `regmap_mmio_get_min_stride()`
  - `regmap_mmio_gen_context()`
- Core accessors:
  - `regmap_mmio_write()`
  - `regmap_mmio_read()`
  - `regmap_mmio_noinc_write()`
  - `regmap_mmio_noinc_read()`
- Exported APIs:
  - `__regmap_init_mmio_clk()`
  - `__devm_regmap_init_mmio_clk()`
  - `regmap_mmio_attach_clk()`
  - `regmap_mmio_detach_clk()`

The file defines many width- and endian-specific helpers such as `regmap_mmio_write16be()` or `regmap_mmio_ioread32le()`, which are selected once at initialization and then used through function pointers.

## Control Flow

Initialization begins in `regmap_mmio_gen_context()`. It validates that `reg_bits` is 8, 16, or 32, rejects nonzero `pad_bits`, derives the minimum legal stride from `val_bits`, and rejects impossible combinations such as relaxed MMIO together with I/O-port mode.

It then allocates a context and chooses a pair of function pointers based on:

- register value width: 8, 16, or 32 bits
- value endianness: little/default/native or big/native
- access style: normal MMIO, relaxed MMIO, or I/O-port helpers

If a clock name was supplied, the function acquires and prepares the clock before returning the context.

At runtime, `regmap_mmio_write()` and `regmap_mmio_read()` optionally enable the clock for each access, invoke the chosen accessor, then disable the clock again. The no-increment helpers perform repeated access at one fixed register offset, using `writesb/writesw/writesl` or `readsb/readsw/readsl` where possible and emulating big-endian FIFO operations with explicit byte swaps when necessary.

The public init functions wrap the generated context in regmap core. `regmap_mmio_attach_clk()` and `regmap_mmio_detach_clk()` let callers bind an already-owned clock after regmap creation instead of having this backend acquire it by name.

## Dependencies

- Linux MMIO and I/O-port primitives (`readl`, `ioread16be`, `writesw`, etc.).
- Clock framework for optional per-access clock enabling and prepare/unprepare.
- Regmap core for bus abstraction and endian policy lookup.

## Integration Points

- Used by drivers that expose registers in MMIO or port I/O space.
- Supports regmap `fast_io`, raw single-register accesses, and no-increment register operations expected by FIFOs or mailbox-like windows.
- The optional clock management allows integration with devices whose register block is only accessible while a bus or peripheral clock is prepared.

## Risks

- Misstating `val_bits`, `reg_stride`, or endianness at configuration time will select the wrong accessors and corrupt register semantics.
- Per-access clock enable/disable adds latency and assumes the clock can be toggled around every register touch.
- `regmap_mmio_attach_clk()` overwrites the context clock pointer without defensive checks against an already-attached clock, so callers need disciplined ownership.
- Big-endian no-increment paths are emulated rather than using native block helpers, which is correct but slower and easier to overlook during maintenance.

## Test and Build Signals

- No local unit tests are present.
- Build coverage is mainly through compile-time width/endian combinations.
- Generic regmap KUnit tests cover the higher-level semantics this backend must honor, but MMIO-specific clock and accessor selection behavior depends on runtime integration.
