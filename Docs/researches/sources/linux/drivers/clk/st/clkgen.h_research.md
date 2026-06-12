# Research: sources/linux/drivers/clk/st/clkgen.h

## Purpose
This header centralizes the ST clockgen register-field abstraction used by the mux, PLL, and fsynth drivers.

## Important APIs/Data Structures
`struct clkgen_field` stores an MMIO offset, bitmask, and shift. `clkgen_read()` and `clkgen_write()` implement masked field access. The `CLKGEN_FIELD`, `CLKGEN_READ`, and `CLKGEN_WRITE` macros compact field declarations and runtime access through driver-specific `pll->regs_base` and `pll->data`.

## Control Flow
There is no standalone control flow. Callers use the inline helpers to read or update bitfields in shared register blocks. The macros assume the caller has a `regs_base` and a `data` object with named `clkgen_field` members.

## Dependencies
It depends on `readl()`/`writel()` MMIO helpers and on the including C files defining compatible object layouts. It also declares the external `clkgen_a9_lock`.

## Integration Points
Every ST clockgen implementation file in this subset includes it. It is the common register-access contract that keeps the register descriptions in data tables instead of open-coded shifts and masks.

## Risks
The helper performs read-modify-write without its own locking, so correctness depends on callers providing the right spinlock discipline. The macros are also structurally coupled to caller field names, which makes refactors fragile.

## Test/Build Signals
Build success depends on this header matching the runtime structures used by the C files. Runtime signals are indirect: if field offsets, masks, or shifts are wrong, all dependent drivers misreport rates or write incorrect control bits.
