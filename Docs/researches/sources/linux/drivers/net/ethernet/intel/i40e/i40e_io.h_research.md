# Research: sources/linux/drivers/net/ethernet/intel/i40e/i40e_io.h

## Purpose

`i40e_io.h` is the narrow MMIO access shim for the i40e driver. It gives the rest of the driver uniform register read/write helpers (`rd32`, `wr32`, `rd64`) over `struct i40e_hw::hw_addr`, plus an `i40e_flush()` helper that forces posted writes to reach hardware by reading `I40E_GLGEN_STAT`.

## Important APIs/Data Structures

- `wr32(a, reg, value)` writes a 32-bit register value with `writel()`.
- `rd32(a, reg)` reads a 32-bit register value with `readl()`.
- `rd64(a, reg)` reads a 64-bit register with `readq()`.
- `i40e_flush(a)` reads `I40E_GLGEN_STAT` as a write-posting flush.
- The header depends on an `i40e_hw`-like object with an `hw_addr` MMIO base pointer and on `I40E_GLGEN_STAT` from the register definitions.

## Control Flow

There are no functions with runtime control flow. The macros expand directly at call sites. A typical write sequence in the HMC or ethtool code is `wr32(...)` one or more times followed by `i40e_flush(...)` when the caller needs ordering or immediate visibility.

## Dependencies

- Includes `<linux/io-64-nonatomic-lo-hi.h>` to provide low-first `readq`/`writeq` behavior for 32-bit kernels.
- Consumes Linux MMIO primitives `readl`, `writel`, and `readq`.
- Requires `I40E_GLGEN_STAT` from the i40e register map. This header itself does not include `i40e_register.h`, so users must include register definitions through their broader header chain.

## Integration Points

- `i40e_hmc.h` uses `wr32` in HMC segment descriptor programming macros.
- `i40e_lan_hmc.c` uses `rd32` to discover HMC object capacities/sizes and `wr32` to program FPM base/count registers.
- `i40e_ethtool.c` uses `rd32`, `wr32`, and `i40e_flush` for register dumps, interrupt tests, coalescing register programming, RSS/hash programming through adjacent wrappers, and other hardware-facing ethtool operations.

## Risks

- These macros do no validation; bad register offsets or a bad `hw_addr` become direct MMIO faults or incorrect hardware state.
- `rd64` relies on the included non-atomic low/high implementation for 32-bit kernels; callers must understand hardware semantics for registers where 64-bit atomicity matters.
- `i40e_flush()` assumes reading `I40E_GLGEN_STAT` is a safe and sufficient flush for prior posted writes.
- Macro arguments can be evaluated more than once only through pointer arithmetic and primitive calls; callers should still avoid side-effect-heavy arguments for readability.

## Test/Build Signals

- Compile coverage is the primary signal because this header is macro-only.
- Hardware or emulation tests that exercise register programming paths validate that `hw_addr + reg` addressing is correct.
- Functional signals include successful driver probe, HMC setup, ethtool register dump, interrupt moderation programming, and no sparse/build warnings around MMIO access sizes.
